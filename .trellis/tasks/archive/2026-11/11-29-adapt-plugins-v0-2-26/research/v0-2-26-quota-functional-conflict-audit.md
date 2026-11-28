# Quota functional conflict audit for v0.2.26

## Method

Reviewed all 152 commits in `v0.2.25..v0.2.26`: 78 single-parent commits and 74 merge commits.

| Input | Commit |
| --- | --- |
| Base v0.2.25 | `348997267d756eab5729bb6b78a275a15d18796a` |
| Target v0.2.26 | `9494105c7e350937a61bd78b3f913a5a10867f58` |
| Annotated target tag object | `bb3690b32171c0f6003b55e00ddb66a8026bbcdb` |

Read the full quota patch and every contract in `.trellis/spec/backend/api-key-quota.md`.
Read both worker task files and the current adaptation design.
Reused the pristine target and accepted-quota trees from the earlier audit.
Restored a public history clone because the earlier history clone was unavailable.

The review used commit file inventories, relevant commit diffs, combined merge paths, and the complete target delta.
The filter included direct patch files and their callers, persistence, scheduler, HTTP, credential, DTO, and frontend dependencies.
The complete target delta has 201 changed files.
The ledger below records a verdict for every commit, including changes outside this dependency set.

Some topic branches start before v0.2.25.
Their synchronization merges import old account and billing changes relative to their first parent.
Those imported files are not new v0.2.26 behavior when the base already contains the same code.
The review checked final base-to-target changes and combined merge paths to avoid counting those imports twice.

Evidence notation:

- `U` means a pristine file at target commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
- `P` means a line in `plugins/sub2api-quota-extension/patches/quota-extension.patch` as reviewed.
- File paths after `U` are relative to the upstream repository.
- Commit abbreviations in the ledger are unique 12-character prefixes in the reviewed range.

For focused checks, merged only the five rejected hunks into the temporary quota tree.
The merge retained `opsService`, `opsMonitoring`, `sort`, and the native Gemini branch.
It added the complete API-key refresh branch from the patch.
This produced the design's proposed behavior, before the refresh-key correction described below.

### Result

No new upstream implementation duplicates the plugin's API-key quota probe or script runtime.
No new target write path removes the plugin's quota keys or bypasses its locked merge.
The provider merge must retain upstream error monitoring.
The proposed refresh-key merge still loses native Gemini API-key inputs.
That loss is reproducible when those inputs change without a different `updated_at` value.

## Conflict table

| Commit | Area | Verdict | Evidence | Minimal fix and coverage |
| --- | --- | --- | --- | --- |
| `8decae97790c4875b07e940819233878262688a7` | Usage provider | Behavior conflict at the merge boundary. Replacing upstream wiring would silently omit error counts. | U `backend/internal/service/wire.go:241`, `:257`. U `backend/cmd/server/wire_gen.go:211`. U `backend/internal/service/account_usage_service.go:1565` returns no error reader when `opsMonitoring` is nil. P `5`, `2016`, `2025` add dependencies at the same boundary. | Keep `opsService` and its assignment. Append `httpUpstream` and `cfg`. Add a provider test that checks both monitoring and quota dependencies. Existing native error-count tests passed after the temporary merge. |
| `8decae97790c4875b07e940819233878262688a7` | Imports and response fields | No conflict after the import merge. Error counts are local statistics, not remote quota. | U `backend/internal/service/account_usage_service.go:12`, `:165`, `:1543`, `:1593`. P `1692`, `1705`, `1716`. | Retain `sort` and add `net/url` and `internal/config`. Keep `WindowStats.UpstreamErrors`. No quota DTO replacement is needed. |
| `cc2a2616d84d2d685818a37e784a381474f2e5dc` | Gemini API-key refresh | Semantic shadowing in the proposed merge. The early API-key return hides new native tier inputs. | U `frontend/src/utils/accountUsageRefresh.ts:73`, `:79`, `:100`. U `backend/internal/service/gemini_quota.go:372` derives native limits from these credentials. P `2630` returns an API-key snapshot before native Gemini inputs. P `2211` refreshes only after the key changes. | In P `2630`, include native Gemini inputs for API-key accounts without scripts. Preserve `oauth_type`, `project_id`, `tier_id`, `last_used_at`, and session-window columns. Test unchanged `updated_at`, both caches, and row replacement. |
| `5f12044f59d6cc317f9bf64861fc023c02620434` | Native usage refresh | No conflict from this commit in the target delta. The base already contains the generic watcher and native snapshot design. API-key omission remains a related baseline limitation. | U `frontend/src/components/account/AccountUsageCell.vue:1850`. U `frontend/src/views/admin/AccountsView.vue:1483`. P `2211`, `2630`, `2680`. The final utility delta from v0.2.25 adds Gemini credential inputs only. | Keep native passive behavior. Do not restore the topic branch's earlier separate watcher functions. Include native API-key inputs in the correction above. |
| `2e8b1ad7fa294f06282903d609db5396a3336a25`, `14f949cbe2d94ddba9aab81aed611c6673e65b55` | Fractional Antigravity quota | No conflict. Native model percentages use `float64`. Plugin window percentages already use floating-point values. | U `backend/internal/service/account_usage_service.go:196`. U `frontend/src/components/account/AccountUsageCell.vue:347`. U `frontend/src/components/account/UsageProgressBar.vue:184`. P `810`, `1277`, `2484`, `2525`. | Keep `precise-percent` at native Antigravity call sites. Keep the plugin reset tooltip. No type conversion or duplicate progress component is needed. |
| `e8d71b932ea515f122fbd492ee429048b42231c1` | Antigravity local statistics | No conflict. The new row contains local request, token, and cost totals for OAuth accounts. | U `frontend/src/components/account/AccountUsageCell.vue:224`. P `2071`, `2097`, `2145` affect API-key script selection and remote quota display. | Keep both changes. A native OAuth row does not select the script branch. |
| `0cceee50e07ba45c24c7e8f62503796df3ff76c2` | Progress label layout | No conflict. Minimum label width and the reset tooltip change separate parts of the component. | U `frontend/src/components/account/UsageProgressBar.vue:134`, `:195`, `:202`. P `2525`, `2544`. | Keep the native label classes and precise percentage code. Add the tooltip without replacing the script section. |
| `c2f3bcfe3f7d55a2c062b99dd5d4c7cb1c25890f`, `5f9c4d0135e03cea65661095dea795a61d0d748c` | Antigravity exhaustion and retry cooldown | No conflict. Native response-driven cooldown remains separate from plugin probe persistence. | U `backend/internal/service/antigravity_gateway_retry.go:136`, `:287`, `:936`. U `backend/internal/repository/account_repo.go:2568`. P `453`, `758`, `1187`, `1625`. | Keep native cooldown dispatch. Keep plugin prefix guards. Native retry tests passed with the merged patch. No second cooldown scheduler is needed. |
| `33ce4ae91484946c1db425349c970a627d8534d2` | Proxy/network cooldown | No conflict. The OpenAI reachability cooldown changes to 30 seconds. The existing non-quota reason and monotonic setter remain. | U `backend/internal/service/openai_upstream_transport_error.go:17`, `:136`, `:168`, `:191`. U `backend/internal/repository/account_repo.go:2576`. P `461`, `474`. | Retain the non-quota pause. Plugin recovery must not clear it. The patch already has that guard. |
| `f3a0a652451d4ce395e98f5ad3cd7732ef80a29b` | Zhipu overload | No conflict. The change adds an overload marker to the existing frequency classifier. | U `backend/internal/service/ratelimit_cn_providers.go:141`, `:185`, `:218`. P `1187`, `1625`. | Retain native CN snapshots and threshold priority. No quota-key rename or new pause owner is needed. |
| `650fab97d2c3`, `cbe5bfd1cba4` | Claude passive samples | No conflict. New successful-response samples apply only to Anthropic OAuth or setup-token accounts. | U `backend/internal/service/gateway_forward_as_chat_completions.go:203`. U `backend/internal/service/gateway_forward_as_responses.go:211`. P `1725`, `2145`, `2211`. | Keep the passive sample path and native watcher branch. It cannot execute an API-key script or replace API-key quota state. |
| `0c7d3ff58c64075aed0cb2f819a4e47d80bca7be`, `fd2f9770a225811b1e0cfe1ab47de604a9c85695`, `2ad419706d4cd52bd34b6afd928722cc9feac32e` | Proxy list refresh | No conflict. Sequence guards update proxy choices and counts, not account connection identity. | U `frontend/src/views/admin/AccountsView.vue:633`, `:844`. P `2231`, `2299`, `2663`. | Keep proxy refresh handlers. A saved proxy change still changes the plugin refresh key and clears its old quota state. |
| `1ba1ae8ef026f80a9282d9f2f7ea8098207f540a` | Proxy metadata | No conflict. Exit IP and check time do not change proxy credentials or the transport contract. | U `backend/internal/service/admin_proxy.go:582`, `:594`. U `frontend/src/types/index.ts:989`, `:1020`. P `400`, `1532`. | Keep the existing locked proxy identity comparison. No new identity key is needed for display metadata. |
| `afd87f38be65d5bbd37e6a94ed744952772cd31c`, `8cbd318de30a0b34f19853c0e0cf02e17640c2a5`, `5d3ec1aa16378c3ab61246049801faed73bcf65c` | Help and detail tooltips | No conflict. `HelpTooltip` retains `widthClass` and its default content slot. | U `frontend/src/components/common/HelpTooltip.vue:5`, `:83`, `:140`, `:147`. P `2371`, `2450`. Create/Edit changes replace unrelated scheduling help. | Keep the shared component. The quota editor's slot remains valid. |
| `21a95dbaa870aaa7dce1e2a461af5996b6a78e99`, `5c95c63e15e2ace07baaa60867f72edf5abee49a` | New account options | No conflict. New `extra` keys affect reasoning fields and image model declarations, not quota authentication or target selection. | U `backend/internal/service/openai_gateway_ollama_cloud_cc_reasoning.go:21`, `:59`. U `backend/internal/service/openai_codex_models_service.go:1342`. P `441`, `1814`, `1936`. | Preserve unrelated `extra`. Do not add these display/protocol-body options to the billing identity. |
| `a1c7be6e907f1c932cb6e966d4692395ea89ebc5` | Usage DTO and channel option | No conflict. Response-model exposure affects user usage logs. Admin account usage returns `UsageInfo` directly. | U `backend/internal/handler/admin/account_handler.go:2581`, `:2772`. U `backend/internal/service/channel_service.go:512`. P `1705`, `2038`, `2605`. | Keep the new channel argument on `NewUsageHandler`. Do not route quota fields through the user usage-log DTO. |
| `85cf1143326b8f6d4b9d3fd17b24b1b955e14de4` | Request memory | No conflict. Gateway payload lifetime changes do not change shared probe transport or its context flags. | U `backend/internal/repository/http_upstream.go:245`, `:367` remain unchanged. P `867`, `1140`, `1542`, `1560`. | Retain the patch's request deadline, body bound, and shared transport. |
| `c3219a14ed48c5a8cf2c53f3a346686f77110721` | Sticky binding CAS | No conflict. Session-to-account binding CAS uses a different store and identity from quota persistence. | U `backend/internal/repository/gateway_cache.go:98` adds sticky binding CAS. U `backend/internal/repository/account_repo.go:635` remains unchanged. P `400`, `491`, `545`. | Keep both CAS checks. They protect different state. |

## Duplicate-feature analysis

The range adds no second arbitrary-API-key `GET /v1/usage` client, `queryQuota` runtime, or quota-script preview route.
It adds no second `apikey_quota_*` state owner or shared unsupported-identity implementation.
The final delta contains no new account migration or quota key with those names.

Antigravity native quota, native CN balance/quota, Ollama, OpenCode, and upstream billing already exist in the base.
The new Antigravity work changes precision, local statistics, and reaction to response errors.
Those functions do not replace the plugin's general probe.

The billing probe reads `/v1/sub2api/billing`, not the plugin's usage windows.
The native service still delegates persistence to `UpdateUpstreamBillingProbeSnapshot` at U `backend/internal/service/upstream_billing_probe.go:898`.
P `1966` through `2007` adds the required shared unsupported memoization around that existing service.
Both endpoints can run for a supported relay because their results differ.
This is the specified behavior, not a new duplicate feature.

Do not delete the plugin probe, script execution, locked writer, native usage fallback, or frontend guards to reduce textual overlap.

## Write-path and scheduler-path analysis

### Addendum 1: write paths

**Verdict: no new v0.2.26 write path bypasses the quota merge or deletes its keys.**

The target delta leaves these files unchanged:

- `backend/internal/repository/account_repo.go`
- `backend/internal/repository/scheduler_cache.go`
- `backend/internal/service/admin_account.go`
- `backend/internal/service/account_service.go`
- `backend/internal/service/account_credentials_persistence.go`
- `backend/internal/service/crs_sync_service.go`
- `backend/internal/handler/admin/account_handler.go`

The reviewed synchronization merges contain historical changes in some of these files.
Their combined changes do not add a target write-path change beyond the base.

U `account_repo.go:528` still calls `lockAndMergeAccountProbeExtra` before the full-row `SetExtra` at `:543`.
The locked SELECT at `:635` still compares platform, type, full credentials, and proxy identity.
Its column list ends at `:682`, and its scan ends at `:730`.
P `214`, `227`, `238`, and `249` extend those same owners with current quota, expiration, and pause state.
No upstream column addition changes the patch's new scan positions.
P `203` adds clear-only pause handling to `updateLockedAccount`.
Upstream does not introduce another pause write into that builder.

U `account_repo.go:2881` uses a JSONB merge for `UpdateExtra` at `:2914`.
It does not replace the full `extra` map.
P `290` adds null-key removal to that expression.
Native OAuth/usage updates continue to merge their own named keys.
New Claude samples call `UpdateSessionWindow` only for OAuth/setup-token accounts.

U `account_repo.go:866` has a separate credential writer.
Its CASE expressions remove named native snapshots and preserve other `extra` keys at `:925`, `:944`, and `:953`.
U `backend/internal/service/account_credentials_persistence.go:28` remains its shared caller.
This helper and its OAuth refresh callers do not change in this range.
Status setters change status columns and do not replace `extra`.

Admin import uses `CreateAccount` at U `backend/internal/handler/admin/account_handler.go:2144`.
Existing CRS import also creates rows directly at U `backend/internal/service/crs_sync_service.go:393` and corresponding provider branches.
The range does not add or alter those imports.
P `1781` scrubs managed quota observations on admin create.
P `1771` scrubs observations on duplicate while retaining the script configuration.
The report does not claim that every pre-existing direct repository caller has admin-service validation.

### Addendum 2: scheduler paths

**Verdict: no new upstream scheduler path bypasses quota eligibility or invalidates the fallback.**

U `backend/internal/service/account.go:208` checks the pause deadline.
U `:211` checks `IsQuotaExceeded` for account quota support.
P `758` adds remote exhaustion to that existing method.
U `backend/internal/service/account_scheduling_threshold_eval.go:53` selects native candidates first.
P `1187` adds remote candidates only when the native winner is nil.
The candidate helpers remain unchanged at U `:416`, `:481`, and `:508`.
The numeric parser remains at U `backend/internal/service/account.go:3334`.
No new native candidate branch changes that priority in this release.

U `backend/internal/repository/scheduler_cache.go:1589` remains the patch's cache-filter insertion point.
P `732` adds the remote scheduling keys to the native allowlist.
The range does not change snapshot filtering, outbox production, or detached snapshot synchronization.
P `384` and `516` keep those paths for the quota writer.

The new Antigravity exhaustion branch calls the existing error handler at U `antigravity_gateway_retry.go:136` and `:936`.
The new final-retry logic changes model cooldown duration at `:287`.
It does not write `apikey_quota_*` or clear the quota pause.
The Zhipu change adds one overload phrase, at U `ratelimit_cn_providers.go:141`.
It retains the existing CN quota guard at `:185`.

The transport reason remains `upstream transport error (proxy/network): ` at U `openai_upstream_transport_error.go:168`.
Its writer still calls `SetTempUnschedulable` at `:191`.
U `account_repo.go:2576` accepts only a later deadline.
P `461` permits quota writes only for absent, expired, or quota-owned pauses.
P `474` clears only quota-owned pauses.
Thus a quota success does not clear a live network pause.
If native code later overwrites a quota pause with a later non-quota pause, remote exhaustion keys still block account quota eligibility.

The pre-existing general clear at U `account_repo.go:2640` is unconditional.
The release adds no caller that makes this a new quota-clear path.
Keep explicit administrator recovery separate from automatic quota recovery.

### Addendum 3: admin CRUD and identity

**Verdict: no new CRUD entry point or routing/authentication key requires another identity update.**

U `backend/internal/service/admin_account.go:494`, `:595`, `:973`, and `:1002` remain the four main write paths.
U `:159` remains the duplicate-extra helper.
P `1771` through `1959` covers their quota cleanup, script normalization, and identity checks.

U `backend/internal/service/account_service.go:161` has no bulk Platform, Type, or ClearProxy field.
U `backend/internal/service/admin_service.go:463` has the same restriction.
Platform and Type in its filter select rows. They do not update those columns.
U `account_repo.go:3181` still uses `ProxyID == 0` to clear a proxy.
P `1906` clears quota state when a bulk proxy or identity field changes.

P `1936` includes `api_key`, `base_url`, header overrides, `api_protocol`, `api_base_urls`, `provider_mode`, and `account_mode`.
New `openai_chat_reasoning_content` and `image_input_models` options are `extra` values, not new authentication credentials.
Kimi model recognition and reasoning settings change request bodies and catalogs.
They do not change the selected quota endpoint, key, proxy, or auth mode.
No new sensitive credential key appears in this range.

### Addendum 4: billing probe

**Verdict: no upstream billing-probe change conflicts with the plugin.**

The billing service and its repository writer are unchanged between the two tags.
U `backend/internal/service/upstream_billing_probe.go:891` delegates snapshot persistence.
U `backend/internal/repository/account_repo.go:3055` merges a narrow payload into `extra`.
It does not discard `quota_script`, quota observations, or unsupported identity.
Its CAS still checks credentials, proxy, and prior probe state at `:3068`.

The native failure status changes to `unsupported` only for reason `unsupported`, at U `upstream_billing_probe.go:865`.
P `1996` also normalizes invalid responses and HTTP 501 before that status decision.
P `2006` writes memoization only after snapshot persistence succeeds.
The failure literals and `UpstreamBillingProbeStatusUnsupported` do not change upstream.

U `upstream_billing_probe.go:1111` still accepts concrete API-key platforms.
U `:1152` remains the official-domain helper.
U `:643` retains adaptive target selection.
P `1971` and `1980` add memoization guards to due and enabled-only paths.
Manual probes bypass the `requireEnabled` guard.
No new `RunDue` or manual entry point skips those additions.

## Usage service and HTTP analysis

### Addendum 5: dispatch, force, DTO, and error statistics

**Verdict: dispatch and DTO paths remain compatible. Provider wiring needs the explicit merge in the conflict table.**

U `backend/internal/service/account_usage_service.go:552` forwards single requests to `getUsageForAccount`.
U `:565` does the same for already-loaded accounts.
U `:638` takes the passive shortcut only for Anthropic OAuth/setup-token accounts.
All API-key batch requests reach `getUsageForAccount` at `:641`.
P `1725` inserts script dispatch before native provider dispatch.
Scripts return directly on success or failure, so they do not start default detection afterwards.

Without a script, P `1741` retains native Gemini, Antigravity, and Grok results before the default probe.
The native Antigravity call still receives `forceProbe` at U `:433`.
The plugin default probe checks `forceProbe` before shared memoization at P `1539`.
No new provider branch appears ahead of the plugin insertion point.

Admin single replies return the service value at U `backend/internal/handler/admin/account_handler.go:2581`.
Batch replies return the same values in the usage map at `:2772`.
They do not map through a field-limited account DTO.
P `1705` and `2605` retain `one_day`, `quota_total`, `balance`, and `balance_unit` end to end.
The channel response-model option uses a different usage-log DTO.

U `account_usage_service.go:165` adds optional `WindowStats.UpstreamErrors`.
Its reader checks `opsMonitoring` at `:1565`.
This field neither replaces remote quota fields nor writes scheduling state.
The temporary provider merge kept both upstream monitoring and plugin transport/config fields.

### Addendum 6: HTTP and credentials

**Verdict: no changed transport, TLS, redaction, or URL-policy contract requires a patch change.**

U `backend/internal/service/account_header_override.go:105` still reads effective overrides.
U `:185` still expands context variables and applies the final header values.
U `backend/internal/service/account_credentials_redact.go:5` retains the sensitive key list.
No upstream addition changes these owners.
P `1160` through `1175` still redacts credentials and configured override values from script errors.

U `backend/internal/service/http_upstream_port.go:11` retains the `DoWithTLS` interface.
U `backend/internal/repository/http_upstream.go:245` retains proxy-aware HTTP and TLS dispatch.
U `:367` retains the redirects-disabled flag.
U `backend/internal/service/http_upstream_profile.go:21` and `:50` retain both context helpers.
U `backend/internal/service/tls_fingerprint_profile_service.go:177` retains TLS profile resolution.

U `backend/internal/service/upstream_billing_probe.go:673` keeps the probe deadline.
U `:708` keeps the 64 KiB response bound.
U `backend/internal/service/account_test_service.go:283` retains URL-policy validation.
P `1246` extracts that validation for reuse.
P `867` and `1542` retain the ten-second deadlines.
P `1134`, `1140`, `1150`, and `1552` retain body bounds, disabled redirects, profiles, and the account proxy.
The new gateway memory and protocol work does not alter these transport owners.

## Frontend refresh and display analysis

### Addendum 7: timestamps, caches, eligibility, forms, and reset display

**Verdict: one bounded refresh-key regression remains in the proposed merge. Other reviewed frontend paths are compatible.**

The native credential writer still updates `updated_at` at U `backend/internal/repository/account_repo.go:956`.
Full saves still receive the entity update timestamp at `:513`.
Background billing snapshots already update it at `:3067`.
These timestamp rules do not change in v0.2.26.
P `446` through `489` updates that timestamp only for a changed expiration in the quota writer.
Quota observation updates therefore do not create a new self-refresh loop.
An expiration correction can cause one new list refresh.
Existing billing snapshots can still invalidate API-key cache entries at the billing interval.

U `frontend/src/views/admin/AccountsView.vue:844` captures batch refresh keys.
U `:871` checks per-account request tokens.
U `:917` requires both the matching key and a five-minute TTL.
P `2680` and `2689` add current-key guards to success and failure responses.
Those additions remain present after the upstream proxy-count changes.
U `:1483` uses the shared key to decide whether an auto-refresh row must change.
This makes missing key inputs relevant to both row replacement and cached usage.

U `frontend/src/components/account/AccountUsageCell.vue:1577` retains batch ownership before a single fetch.
P `2162` and `2177` add captured account, request, and key guards.
P `2211` invalidates only the changed API-key account and refreshes it immediately.
The native Claude/Gemini watcher remains after that branch.
U `frontend/src/utils/usageLoadQueue.ts:12` still executes the supplied callback immediately.
No new queue merges requests or removes their account guards.

U `frontend/src/components/account/credentialsBuilder.ts:357` retains multi-protocol eligibility.
P `2154` and `2671` add no-script default fetching only for standard API-key cells with a base URL.
Script accounts remain eligible on all API-key platforms.
Native dedicated cells remain available without a script.
No new platform in this release changes that split.

The Create/Edit changes only replace unrelated scheduling help with `HelpTooltip`.
All patch form references still exist:

| Reference | Pristine evidence | Patch owner |
| --- | --- | --- |
| Create `apiProtocol`, `adaptiveBaseUrls` | U `frontend/src/components/account/CreateAccountModal.vue:4446`, `:4453` | P `2252` |
| Create `antigravityAccountType` | U same file `:4806`, `:6088` | P `2231`, `2260` |
| Create default URL and proxy | U same file `:6177`, native `form.proxy_id` in create payload | P `2260`, `2282` |
| Edit `editApiKey` | U `frontend/src/components/account/EditAccountModal.vue:3680` | P `2336` |
| Edit `defaultBaseUrl`, `billingBaseUrl` | U same file `:4510`, `:4550` | P `2351` |
| Edit `form.proxy_id`, `updatePayload.extra` | U same file save section `:6099`, `:6472` | P `2336`, `2351` |

P `2371` keeps draft result invalidation on script, connection, and modal state changes.
The `HelpTooltip` slot and width prop remain compatible at U `frontend/src/components/common/HelpTooltip.vue:5`, `:140`.

U `frontend/src/components/account/UsageProgressBar.vue:195` still hides reset text when utilization is unknown.
U `:202` retains the native future, expired, and idle countdown rules.
P `2525` adds only the exact-date hover text when a timestamp exists.
U `frontend/src/i18n/locales/en/dashboard.ts:30` and the Chinese equivalent retain `dashboard.platformQuota.resetsAt`.
Upstream precision and label changes do not remove that key or change reset semantics.

### Reproduced refresh-key loss

Compared the pristine target utility with the temporary five-hunk merge under Node v24.21.0.
Used an official Gemini API-key account with the same ID, connection, and `updated_at`.
Changed one input at a time:

| Changed input | Pristine key | Proposed merged key |
| --- | --- | --- |
| `credentials.tier_id` | Changes | Does not change |
| `credentials.oauth_type` | Changes | Does not change |
| `credentials.project_id` | Changes | Does not change |
| `last_used_at` | Changes | Does not change |

OAuth tier changes, API-key base-URL changes, and saved timestamp changes still invalidated the merged key.
Ordinary credential saves normally change `updated_at` and still invalidate the API-key key.
It proves that the API-key branch does not preserve the native snapshot contract when the timestamp remains equal.
The first three fields intersect the new `cc2a2616d84d` behavior.
The omitted local-use input also exists in the v0.2.25 patch.

U `backend/internal/service/gemini_quota.go:385` accepts canonical tiers before its API-key default.
U `backend/internal/service/account_usage_service.go:1115` uses that native quota policy.
U `backend/internal/service/gemini_quota_test.go:42` and `:46` cover free and paid API-key limits.
The tier changes native Pro RPD from 50 to unlimited while the probe connection remains equal.
The comparison used canonical tier strings `aistudio_free` and `aistudio_paid`.
`oauth_type` and `project_id` differences prove key-contract loss only for API-key rows.
U `backend/internal/service/account.go:322` ignores OAuth type for API-key accounts.
The behavior finding therefore rests on `tier_id` and local usage, not those two extra key inputs.

## Required plan changes

1. Keep the five textual hunk merges in the design.
2. State the actual provider fields as `upstreamHTTP` and `upstreamConfig`. The design's illustrative `svc.httpUpstream` and `svc.cfg` names differ.
3. Extend the API-key refresh hunk to preserve native Gemini inputs when no quota script selects a different result.
4. Replace the tests restriction of “only compile fixes” with focused behavior coverage for these merge boundaries.

For item 3, retain every existing API-key snapshot field and add a native Gemini sub-snapshot:

```ts
native_gemini: account.platform === 'gemini' && !hasQuotaScript(account)
  ? [
      account.last_used_at ?? null,
      account.session_window_start ?? null,
      account.session_window_end ?? null,
      credentials.oauth_type ?? null,
      credentials.project_id ?? null,
      credentials.tier_id ?? null
    ]
  : undefined
```

`base_url` already exists in the API-key snapshot.
The existing serializer removes undefined values and preserves stable ordering.
This change belongs in P `2630`, not in another watcher or cache.
Keep the native OAuth/setup-token branch and its original inputs.

Required focused coverage:

- Assert Gemini API-key tier and local-use invalidation with unchanged `updated_at`.
- Assert OAuth tier invalidation, Claude passive refresh, and unrelated metadata stability.
- Assert that single and batch replies with an old key cannot replace a newer result.
- Assert both provider dependencies: quota requests use the shared transport, and enabled monitoring still returns upstream error counts.
- Retain the existing quota CAS, locked merge, partial-source, memoization, and non-quota pause tests.
- Retain native Antigravity fractional percentages, local totals, and immediate exhaustion failover tests.

No additional persistence schema, scheduler, native billing rewrite, or new identity key is required by this upstream delta.

### Checks completed

The temporary five-hunk merge passed this focused command:

```sh
go test ./internal/service ./internal/repository \
  -run 'Test(QuotaScript|UpstreamQuota|UpdateAPIKeyQuotaState|QuotaObservationMergesLockedSources|QuotaBalanceSourceCacheAndReset|QuotaAccountEditUsesNativeTransaction|UpdateExtraAndBulkUpdateStripNilQuotaKeysAndConditionalPause|AccountUsage.*Upstream|AccountToday.*|Antigravity.*QuotaExhausted|Antigravity.*Retry.*Reset|OpenAI.*Transport|CN.*Frequency)' \
  -count=1
```

Result: service package passed in 4.283 seconds. Repository package passed in 3.963 seconds.
These include the plugin's staged script, dispatch, source merge, identity, admin reset, and repository CAS tests.

The native retry and Gemini policy tests require the `unit` build tag.
Ran them with native statistics and the plugin regression tests:

```sh
go test -tags unit ./internal/service \
  -run 'Test(GetTodayStats|GetAccountUsageStats|AntigravityRetryLoop|AntigravityRetrySwitch|HandleSmartRetry_LastRetryInfoControlsCooldown|GeminiQuotaService_QuotaForAccountSkipsThirdPartyAndVertex|QuotaScript|UpstreamQuota)' \
  -count=1
```

Result: passed in 31.170 seconds.
These checks cover monitoring enabled/disabled, query failure, daily error counts, exhaustion failover, final-retry reset handling, and Gemini API-key tiers.
The direct refresh-key comparison reproduced all four omissions in the table above.
No repository implementation file changed during this audit.

## Residual risks

The refresh correction is a report recommendation. It is not implemented in the plugin patch.
The current design therefore needs the behavior change and its regression tests before acceptance.

The audit used local deterministic tests and SQL mocks.
It did not run a live relay, PostgreSQL concurrency load, or browser interaction test.
The two passing Go commands do not establish visual quality or live provider behavior.

The pre-existing direct credential writer does not clear generic quota observations at U `account_repo.go:951`.
Current reviewed callers mainly maintain OAuth/internal credentials, and this release adds no new API-key auth-rotation caller there.
If a future caller rotates an API key through that helper, it must also clear old quota state atomically.
This is a baseline contract risk, not a v0.2.26 regression found in this range.

The pre-existing unconditional `ClearTempUnschedulable` remains available for explicit recovery.
Automatic quota recovery must keep its own prefix-guarded path.
No new unguarded automatic clear was found in the reviewed delta.

Administrator scripts retain the documented Goja process-memory limit risk.
This release does not add a new sandbox or change that limit.

Moved the three temporary source trees and seven comparison/log files to `/Users/minami/.Trash/sub2api-v026-semantics-*`.
Verified that all ten paths left `/tmp` and exist in Trash.
Removed this audit's six finished hc program records.
The earlier audit's Trash artifacts remain separate.

## Complete commit ledger

Each row gives the final verdict for that commit.
“Merge” rows include their inherited feature and any combined resolution in the dependency review.
The conflict table gives detailed evidence for the substantive overlaps.

| Commit | Verdict and reason |
| --- | --- |
| `9494105c7e35` | No conflict. Reverts updater checksum changes outside quota dependencies. |
| `cd3a998434e1` | No conflict. Merges AI Studio thought-signature request conversion. |
| `122cda98960a` | No conflict. Merge resolution preserves stream tool-call indexes. |
| `8d5b3fda3c57` | No conflict. Merge resolution joins assistant commentary after tools. |
| `86bae77dab9f` | No conflict. Merges Responses argument parsing. |
| `a2336680151c` | No conflict. Merges native Antigravity response cooldown. See conflict table. |
| `2eaf0e645d8e` | No conflict. Changes user registration email verification, not provider account creation. |
| `5b2498bac9c2` | No conflict. Merges native Anthropic output-token accounting. |
| `60793b1bde7c` | No conflict. Merges stream terminal-event handling. |
| `8fbc096757a0` | No conflict. Merges help/detail tooltips without changing editor refs. |
| `099818d1645d` | No conflict. Merges fractional Antigravity values and preserves native call sites. |
| `efda6f6fb0f1` | No conflict. Adds thought signatures to request history only. |
| `bb58d8103e45` | No conflict. Accepts JSON object tool arguments. |
| `63b5e11e0403` | No conflict. Joins assistant commentary in protocol conversion. |
| `59caf6d08b81` | No conflict. Separates parallel stream tool calls. |
| `cd65afc0fde8` | No conflict from its precision resolution. It inherits the recorded provider boundary. |
| `c2f3bcfe3f7d` | No conflict. Reuses native response cooldown for Antigravity exhaustion. |
| `418bcedbbd15` | No conflict. Changes third-party user sign-up verification. |
| `289791ab2b90` | No conflict. Preserves output-token counts from native message-start events. |
| `a0522fae7f3a` | No conflict. Changes stream completion status for truncated responses. |
| `4233cc3d8018` | No conflict. Merges moderation for Anthropic URL images. |
| `959d365324b5` | No conflict. Moderates request images, not quota HTTP. |
| `8aa4d392885f` | No conflict. Merges Claude passive header sampling for protocol bridges. |
| `aaec3887d027` | No conflict. Resolves OAuth deadline test fixtures. |
| `a2df5a86e942` | No conflict. Resolves pre-content keepalive test fixtures. |
| `d3ae7a17a6ff` | No conflict. Merges WebSocket timing test fixtures. |
| `affdc20c02b9` | No conflict. Merges gateway payload-memory changes. |
| `7c6cbda9749e` | No conflict. Merges Grok test synchronization only. |
| `f7e0191ac234` | No conflict. Resolves Kimi model catalogs and request reasoning. |
| `25a65452f268` | No conflict. Resolves Anthropic URL-image representation. |
| `1d65de5cae99` | No conflict. Merges protocol-capability failover. |
| `6e537028d494` | No conflict. Merges label minimum width, separate from reset tooltip. |
| `6215b9fe5fe7` | No conflict. Resolves tool-result image ordering. |
| `18f8813da3af` | No conflict. Merges local Antigravity OAuth statistics. |
| `eaf4521e78dc` | No conflict. Merges compact failure-event model labels. |
| `2b47d8a36cf0` | No conflict. Merges updater checksum work, later reverted. |
| `fa375e60e180` | No conflict. Strips a Kimi reasoning placeholder from request JSON. |
| `8950e12524b0` | No conflict. Encodes OpenCode session hints as valid JSON. |
| `cbe5bfd1cba4` | No conflict. Adds native Claude OAuth passive header samples. |
| `8cbd318de30a` | No conflict. Replaces unrelated modal help and bounds tooltip position. |
| `5d3ec1aa1637` | No conflict. Bounds local usage detail tooltips. |
| `e38f8ad784d0` | No conflict. Merges proxy-choice count refresh. |
| `96148ee93ba6` | No conflict. Merges image safety reporting. |
| `397f66aebf80` | No conflict. Changes risk-control detection and display. |
| `2ad419706d4c` | No conflict. Preserves older successful proxy-list refreshes. |
| `abe5903a1749` | No conflict. Resolves allocation tests and gateway capability failover. |
| `fd2f9770a225` | No conflict. Refreshes proxy counts without changing saved account identity. |
| `75e6df8f4a6e` | No conflict. Records image safety-system rejections. |
| `650fab97d2c3` | No conflict. Samples only Anthropic OAuth/setup-token response headers. |
| `dedeb65c1d41` | No conflict. Merges bundled Codex prompts and model metadata. |
| `212f5e5dcf9f` | No conflict. Merges group MCP injection in Antigravity transforms. |
| `187d8e5bbf1b` | No conflict. Merges Anthropic reasoning-token accounting. |
| `8feae1b49cf9` | No conflict. Resolves admin usage username display and export. |
| `3273ae991355` | No conflict. Merges MCP consent selection styling. |
| `07c52fe25b12` | No conflict. Merges gateway allocation test isolation. |
| `ca236afc8c22` | No conflict. Merges Gemini CLI SSE keepalive compatibility. |
| `8ac5f4de71c9` | No conflict. Merges final retry reset handling for native Antigravity cooldown. |
| `126d7743e2a3` | No conflict. Adds requested model to compact failure events. |
| `6637b280aab0` | No conflict. Maps Anthropic thinking tokens to response usage. |
| `85cf1143326b` | No conflict. Changes gateway payload retention, not shared probe transport. |
| `c5622ce6cfa7` | No conflict. Updates bundled Codex prompts and model metadata. |
| `b5e9549c5478` | No conflict. Reads group MCP injection during Claude transformation. |
| `81ce8356d9a2` | No conflict. Merges image-input model declarations. |
| `06e7a2ed4bd0` | No conflict from its model-catalog resolution. It inherits the recorded provider boundary. |
| `eef63ee7cda5` | No conflict. Resolves channel response-model DTO additions, separate from admin account usage. |
| `76d8d976d546` | No conflict. Resolves DeepSeek reasoning defaults. |
| `3db5753641fb` | No conflict. Merges raw-chat reasoning compatibility. |
| `164d7056ed95` | No conflict. Resolves proxy display metadata types. |
| `7b2a5f5d484e` | No conflict. Merges tooltip scroll positioning. |
| `821701e45bed` | No conflict. Merges OpenCode user-agent version changes. |
| `ab00fef989db` | No conflict. Merges Command Code image capabilities. |
| `bb7fb85cd562` | No conflict. Merges SSE keepalive accounting. |
| `e55f9db05628` | No conflict. Merges moderation queue allocation changes. |
| `3dd9a2495776` | No conflict. Resolves versionless Antigravity identity tests. |
| `2c5325ace8eb` | No conflict. Resolves optional thought-summary configuration. |
| `be8dfee8b296` | No conflict. Merges proxy counts into dialogs. |
| `f3ea22ec91f2` | Behavior conflict at inherited provider boundary. Keep monitoring with quota dependencies. |
| `8ace90b8d050` | No conflict. Merges Gemini stream token metadata preservation. |
| `62b3fa1aacdc` | No conflict. Merges a Zhipu frequency classifier marker. |
| `a55adce0aae8` | No conflict. Merges native transport cooldown durations. |
| `d081e563f74f` | No conflict. Merges stream tool-name restoration. |
| `6f34149c15de` | No conflict. Resolves sticky-session CAS, separate from quota CAS. |
| `ddc855a51d19` | No conflict. Resolves requester display in ops errors. |
| `e3eb96c0b5f5` | No conflict. Merges terminal request-context normalization. |
| `4ecec232d8bb` | Semantic shadowing inherited from the tier-key change. See `cc2a2616d84d`. |
| `fc2471c2d52a` | No conflict. Adds username to usage-log table and export. |
| `8c4336eb581a` | No conflict. Localizes user usage-log DTO mapping. |
| `a1c7be6e907f` | No conflict. Adds channel response-model display, separate from quota fields. |
| `2945ecf89b83` | No conflict. Selects a valid DeepSeek reasoning default. |
| `5c95c63e15e2` | No conflict. Adds image capability declarations in unrelated `extra`. |
| `21a95dbaa870` | No conflict. Adds raw-chat reasoning option in unrelated `extra`. |
| `afd87f38be65` | No conflict. Retains tooltip props and slots after scroll fixes. |
| `1ba1ae8ef026` | No conflict. Adds proxy check/display metadata without auth changes. |
| `b3fdd01f0bea` | No conflict. Updates native OpenCode user-agent version. |
| `f90198a5ee97` | No conflict. Adds Command Code image catalog capability. |
| `1f5ca63440be` | No conflict. Counts response keepalive bytes across gateway attempts. |
| `fe72ddf1ae7e` | No conflict. Allocates moderation queues on demand. |
| `2b836b7b7c26` | No conflict. Parses versionless Antigravity prompt identity. |
| `876f137d8fbf` | No conflict. Makes upstream thought summaries optional in gateway config. |
| `8decae97790c` | Behavior conflict at provider boundary. The temporary merge preserves both features. |
| `0c7d3ff58c64` | No conflict. Adds proxy counts to existing account dialogs. |
| `52b5d71d6073` | No conflict. Preserves Gemini stream token metadata, not account quota windows. |
| `0f6671457132` | No conflict. Sets embedded version text only. |
| `f3a0a652451d` | No conflict. Uses existing native frequency cooldown for Zhipu overload. |
| `3313acad75f5` | No conflict. Resolves Kimi model/protocol support against existing main. |
| `33ce4ae91484` | No conflict. Shortens native reachability cooldown with the existing reason. |
| `3b6095912cdf` | No conflict. Changes MCP consent selection styling. |
| `5dcf1801da3b` | No conflict. Resolves URL-image protocol conversion. |
| `30fe563b1fc9` | No conflict. Restores split stream tool names. |
| `bff0f1554fb2` | No conflict. Changes native Gemini CLI SSE keepalive compatibility. |
| `14f949cbe2d9` | No conflict. Updates fractional native quota test types. |
| `c3219a14ed48` | No conflict. Protects sticky rebinds in a separate cache CAS. |
| `20a6b86a4a66` | No conflict. Isolates gateway allocation measurement. |
| `cc2a2616d84d` | Semantic shadowing. The API-key return omits native Gemini snapshot inputs. |
| `53fa92d0a672` | No conflict. Resolves generic refresh helpers already present in the base. |
| `09c8e612770e` | No conflict. Synchronizes a label-layout topic with base behavior. |
| `2ca3d72c0401` | No conflict. Synchronizes a tool-result ordering topic with base behavior. |
| `e7354a91a130` | No conflict. Resolves local Antigravity OAuth statistics. |
| `1cd583d501f3` | No conflict. Resolves native fractional quota mapping. |
| `bb110fda5307` | No conflict. Adds requester information to ops errors. |
| `88b1924bd971` | No conflict. Normalizes inbound terminal context only. |
| `5f9c4d0135e0` | No conflict. Uses final retry reset data for native model cooling. |
| `08970a804b1a` | No conflict. Adds a native retry cooldown regression test. |
| `8ea6cd527ff8` | No conflict. Changes updater checksums, later reverted. |
| `27f044d45e77` | No conflict. Isolates private Grok test caches. |
| `e281ae3e88b5` | No conflict. Makes an OAuth deadline fixture deterministic. |
| `cda1eadbd62d` | No conflict. Resolves progress label layout without changing reset logic. |
| `0a67cc4507df` | No conflict. Resolves local Antigravity OAuth statistics. |
| `fa8c94405315` | No conflict. Resolves precise native quota values and display. |
| `cd8fabd65a7e` | No conflict. Resolves tool-result ordering against existing main. |
| `fb9ba3f7dd3c` | No conflict. Synchronizes WebSocket timing fixtures. |
| `eb4d34c5e1a1` | No conflict. Stabilizes native keepalive test timing. |
| `5f12044f59d6` | No conflict from this commit. Final generic native refresh behavior already exists in v0.2.25. |
| `557954f1b676` | No conflict. Synchronizes Grok test fixes with base behavior. |
| `5c69ca4c26a4` | No conflict. Go 1.27.4 already matches the final base dependency files. |
| `e6698f1ee09b` | No conflict. Resolves interleaved tool-result transforms. |
| `b74ed3cda478` | No conflict. Synchronizes native Grok quota tests. |
| `217925ca0b19` | No conflict. Isolates signed-history allocation tests. |
| `38605c1fe89a` | No conflict. Tests protocol capability failover. |
| `c62ccd5ee038` | No conflict. Tests Terra protocol capability failover. |
| `71fa80873d7c` | No conflict. Tests gateway selection and capability state. |
| `a4a9c3404ba9` | No conflict. Changes a tools request test fixture. |
| `95efb93c7ae2` | No conflict. Fails over unsupported tool protocol requests without changing quota ownership. |
| `a0c827e97bf2` | No conflict. Resolves Kimi/Terra model catalogs and pricing, not new account writes. |
| `ccac47e18713` | No conflict. Preserves explicit Kimi reasoning preferences. |
| `8dc297ce94b9` | No conflict. Adds Kimi reference pricing. |
| `28eb088cd663` | No conflict. Recognizes Kimi models and request reasoning capabilities. |
| `1dfd0224cd51` | No conflict. Preserves URL image sources in protocol conversion. |
| `0cceee50e07b` | No conflict. Reserves label width before progress bars. |
| `3d23cc9958e7` | No conflict. Orders tool results before media in request transforms. |
| `e8d71b932ea5` | No conflict. Adds local statistics only to native Antigravity OAuth rows. |
| `2e8b1ad7fa29` | No conflict. Preserves fractional native model utilization and optional precise display. |
