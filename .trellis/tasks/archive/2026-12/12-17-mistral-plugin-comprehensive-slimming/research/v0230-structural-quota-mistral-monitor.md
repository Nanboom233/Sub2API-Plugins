# Research: quota, Mistral wallets, and channel monitoring

- Query: Analyze Items 1, 8, and 10 for the current plugin patches.
- Scope: Static analysis of Sub2API v0.2.30 and the current plugin working trees.
- Date: 2026-12-18.

## Sources and notation

- `U:path:line` identifies the unpatched v0.2.30 source in `<tmp>/v0230`.
- `A:path:line` identifies the source after all active patches in `<tmp>/composed`.
- `P:path:line` identifies a file in this repository or its plugin working trees.
- The baseline is the public [v0.2.30 release](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.30).
- The build discovers plugins by sorted path and applies their patches in sorted order. See `P:scripts/build.py:61` and `P:scripts/build.py:81`.
- The current Quota patch passes an application check against the original baseline. The six current Mistral patches also apply in order to a separate baseline copy.
- All active patches apply in build order to the composed copy. This is patch application evidence, not runtime evidence.

The main sources are `A:frontend/src/components/account/AccountUsageCell.vue:1`, `A:backend/internal/service/account_usage_service.go:411`, `A:backend/internal/service/mistral_usage.go:43`, and `A:backend/internal/service/channel_monitor_quota_fetcher.go:20`.
The related Quota contract is `P:.trellis/spec/backend/api-key-quota.md:159`.
The earlier audit and the accepted triage are in `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/v0230-audit-quota-mistral-163.md:1` and `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/v0230-audit-decisions.md:1`.

## Decision

Use two independent observations: a provider-native observation and a custom-script observation.
Render each eligible observation in its own labeled part of the account usage cell.
Keep their scheduling state and refresh owners separate.
For Mistral monitoring, reuse the existing wallet probe through a wallet-aware adapter.
Preserve the wallet fields needed for lane decisions before the monitor derives a status.
This approach needs no Quota check for Mistral and no Mistral check for `quota_script`.

For Item 10, choose Direction A. Clarify the specification to match the existing default behavior.
Keep the native Gemini, Antigravity, and Grok results and errors.
The official-target shortcut returns an empty successful `UsageInfo` for other eligible API-key platforms.
No runtime change is needed for this specification correction.

## Item 1: account cell and independent scheduling state

### Account cell dispatch

`hasQuotaScript` accepts a nonblank string only on an API-key account at `A:frontend/src/utils/accountUsageRefresh.ts:28`.
`showUsageWindows` returns false first for that case at `A:frontend/src/components/account/AccountUsageCell.vue:893`.
The root `v-if` at `A:frontend/src/components/account/AccountUsageCell.vue:2` then selects the generic `v-else` at `A:frontend/src/components/account/AccountUsageCell.vue:697`.
The generic branch shows local statistics, configured local quota bars, and `UpstreamQuotaUsage` at `A:frontend/src/components/account/AccountUsageCell.vue:718` and `A:frontend/src/components/account/AccountUsageCell.vue:752`.
`UpstreamQuotaUsage` shows script errors, five window types, and an optional balance at `A:frontend/src/components/account/UpstreamQuotaUsage.vue:9` and `A:frontend/src/components/account/UpstreamQuotaUsage.vue:18`.
The cell fetches scripted usage even when its provider normally has a dedicated cell at `A:frontend/src/components/account/AccountUsageCell.vue:910`.

Without a script, the root branch selects these views in order:

| Account | Existing view |
| --- | --- |
| Anthropic OAuth or setup token | Claude usage windows and reset-credit control. `A:frontend/src/components/account/AccountUsageCell.vue:4` |
| OpenAI OAuth | Usage windows, cached observation state, and reset control. `A:frontend/src/components/account/AccountUsageCell.vue:128` |
| Antigravity OAuth | Native quota, account state, and local statistics. `A:frontend/src/components/account/AccountUsageCell.vue:223` |
| Grok OAuth | Native quota and local usage. `A:frontend/src/components/account/AccountUsageCell.vue:423` |
| Multi-protocol provider | Eligible Ollama Cloud, then OpenCode Go, then Mistral, otherwise CN quota and balance cells. `A:frontend/src/components/account/AccountUsageCell.vue:517` |
| Gemini with an official API-key target or another eligible type | Gemini usage and quota information. Third-party API-key targets use the generic branch. `A:frontend/src/components/account/AccountUsageCell.vue:557` and `A:frontend/src/components/account/AccountUsageCell.vue:881` |
| Other OAuth or setup token | The root selection follows account type. Actual content follows the preceding provider branches. `A:frontend/src/components/account/AccountUsageCell.vue:893` |
| Other API key, Bedrock, or service account | Generic local statistics, local quota, optional remote quota, or a placeholder. Eligible Ollama and OpenCode cells can also appear. `A:frontend/src/components/account/AccountUsageCell.vue:697` |

The independent billing-probe display and controls are outside this usage-cell dispatch. See `A:frontend/src/views/admin/AccountsView.vue:1328` and `A:frontend/src/views/admin/AccountsView.vue:2012`.
Mistral patch 6 inserts its cell into the multi-protocol chain at `P:plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch:76`.
Quota alters the parent cell at `P:plugins/sub2api-quota-extension/patches/quota-extension.patch:2071`.
The current specification explicitly selects the generic display and hides Ollama for scripts at `P:.trellis/spec/backend/api-key-quota.md:247`.

### Pipeline Q: script and default remote quota

The admin single usage route and batch route reach `AccountUsageService` at `A:backend/internal/handler/admin/account_handler.go:2571` and `A:backend/internal/handler/admin/account_handler.go:2761`.
The service chooses a nonblank script before native usage at `A:backend/internal/service/account_usage_service.go:411`.
The script receives the account key and selected base as data and can call its validated HTTP helper at `A:backend/internal/service/account_quota_script.go:50`, `A:backend/internal/service/account_quota_script.go:107`, and `A:backend/internal/service/account_quota_script.go:266`.
Its result has `session`, `day`, `week`, `month`, `total`, and optional balance fields at `A:backend/internal/service/account_quota_script.go:182`.
On failure the service returns `UsageInfo.error` and does not query a fallback. On success it writes Quota state at `A:backend/internal/service/account_usage_service.go:415`.

Without a script, an eligible custom target can receive a validated `GET /v1/usage` request at `A:backend/internal/service/account_upstream_quota.go:243`.
The code silently keeps the existing result when validation or the request fails.
Successful observations write `apikey_quota_*` state through the repository at `A:backend/internal/service/account_upstream_quota.go:204` and `A:backend/internal/service/account_upstream_quota.go:329`.
`IsQuotaExceeded` consumes that state at `A:backend/internal/service/account.go:3293`.
Threshold evaluation uses native platform candidates first, then Quota candidates when no native candidate wins at `A:backend/internal/service/account_scheduling_threshold_eval.go:53`.
The threshold fallback only runs for platforms admitted by the preceding switch. It is not a general Mistral lane adapter.
The separate billing probe has its own runner, endpoint, settings, and `upstream_billing_probe` state at `A:backend/internal/service/upstream_billing_probe.go:299` and `A:backend/internal/service/upstream_billing_probe.go:471`.
It shares unsupported-target identity state with the default quota probe, not the Mistral wallet snapshot.

### Pipeline M: wallet observation and lane selection

The account cell calls `GET /api/v1/admin/cn-providers/accounts/:id/quota` through the admin API at `A:frontend/src/components/account/MistralQuotaCell.vue:103`, `A:frontend/src/api/admin/cnProviders.ts:54`, and `A:backend/internal/server/routes/admin.go:533`.
The handler calls `CNProviderQuotaService.QueryUsage` at `A:backend/internal/handler/admin/cn_provider_handler.go:33`.
That service selects the Mistral probe at `A:backend/internal/service/cn_provider_quota_service.go:108`.
The probe requests the official budget and subscription endpoints and parses `vibe` and `api` wallets at `A:backend/internal/service/mistral_usage.go:153` and `A:backend/internal/service/mistral_usage.go:198`.
Each wallet can have `used_percent`, `initial_budget`, `reset_at`, and `payg_enabled`.

The writer merges wallet deltas into `accounts.extra.mistral_usage_snapshot` under a row lock at `A:backend/internal/repository/account_repo_mistral_quota.go:177`.
It checks the connection identity and observation time, removes recovered wallet holds, and sends a scheduler update at `A:backend/internal/repository/account_repo_mistral_quota.go:210` and `A:backend/internal/repository/account_repo_mistral_quota.go:246`.
The scheduler projection keeps the snapshot and API fallback setting at `A:backend/internal/repository/account_repo_mistral_quota.go:56` and `A:backend/internal/repository/scheduler_cache.go:1584`.
The forwarding path calls `mistralLane` before it sends a request at `A:backend/internal/service/mistral_http.go:711`.
The script pipeline does not update the Mistral snapshot. The Mistral probe does not update the script observation.
Both independent blocks can therefore affect the same account.

The lane reads each wallet snapshot at `A:backend/internal/service/mistral.go:190`.
If its initial budget is zero or less and PayG is explicitly false, a future reset is the block end.
If that reset is absent or no longer future, each evaluation chooses the current time plus six hours at `A:backend/internal/service/mistral.go:214`.
An unchanged zero-budget snapshot can thus extend the block on every evaluation.
If use is at least 100 percent and PayG is not true, an undated observation blocks only until 15 minutes after its update, if that time remains future at `A:backend/internal/service/mistral.go:230`.
The zero-budget rule requires a known false PayG value. The exhausted-percent rule treats an absent PayG value as false.
Existing shared, overage, and wallet holds also affect the selected lane and API fallback at `A:backend/internal/service/mistral.go:197` and `A:backend/internal/service/mistral.go:245`.

The three modes are `vibe_http`, `vibe_acp`, and `payg` at `A:backend/internal/service/mistral.go:159`.
All three have an official default base in `A:frontend/src/constants/platformCatalog.builtin.json:312`.
The cell has no mode exclusion. For each mode it can probe when its effective host passes the frontend check at `A:frontend/src/components/account/credentialsBuilder.ts:684` and `A:frontend/src/components/account/credentialsBuilder.ts:708`.
The backend also requires an API key, HTTPS, the exact official host, no URL user information, and the default HTTPS port. It applies the outbound URL policy to both fixed billing URLs at `A:backend/internal/service/mistral_usage.go:43`.
The frontend checks HTTPS and hostname but does not enforce all of those backend conditions.
The cell suppresses a zero-budget wallet bar at `A:frontend/src/components/account/MistralQuotaCell.vue:74`, although that wallet can block a lane.

The gateway resolves and validates the account's effective base URL before it calls the Mistral forwarding path at `A:backend/internal/service/openai_gateway_cc_pipeline.go:171` and `A:backend/internal/service/openai_gateway_cc_pipeline.go:232`.
A policy-allowed custom relay can therefore serve Mistral forwarding, subject to that relay supporting the selected mode and request format.
The official wallet probe rejects that relay and the native cell shows a placeholder.
The lane reader itself has no equivalent host test at `A:backend/internal/service/mistral.go:206`.
Normal connection identity changes clear or reject stale wallet state at `A:backend/internal/repository/account_repo_mistral_quota.go:86` and `A:backend/internal/repository/account_repo_mistral_quota.go:210`.
The earlier audit records a separate proxy-edit cleanup gap at `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/v0230-audit-decisions.md:24`.
Do not assume every existing relay account has no old native state.

The cell probes stale data on mount, with a five-minute automatic debounce and a 15-minute authentication backoff at `A:frontend/src/components/account/MistralQuotaCell.vue:31` and `A:frontend/src/components/account/MistralQuotaCell.vue:140`.
An unmounted or ineligible cell cannot provide that refresh.
Mounting both observations repairs refresh only for visible eligible rows.
Unattended recovery needs a separately owned server refresh policy with eligibility, rate limits, failure behavior, identity checks, and lifecycle rules.
The existing CN periodic worker does not list Mistral at `A:backend/internal/service/cn_provider_balance_check_service.go:101`, `A:backend/internal/service/cn_provider_balance_check_service.go:237`, and `A:backend/internal/service/cn_provider_balance_check_service.go:359`.

### Pipeline CN and the same defect class

The same admin quota route probes Kimi, Zhipu, MiniMax, OpenCode Go, Cline, and Command Code through provider-specific paths at `A:backend/internal/service/cn_provider_quota_service.go:144`.
Kimi, Zhipu, and MiniMax coding plans use validated provider endpoints and write provider-specific window keys at `A:backend/internal/service/cn_provider_quota_service.go:161` and `A:backend/internal/service/cn_provider_quota_service.go:293`.
The CN quota cell and balance cell call their own endpoints at `A:frontend/src/components/account/CNProviderQuotaCell.vue:188` and `A:frontend/src/components/account/CNProviderBalanceCell.vue:157`.
The threshold evaluator reads separate provider window keys at `A:backend/internal/service/account_scheduling_threshold_eval.go:361`.
Kimi and DeepSeek PayG use the separate balance service. Zhipu and MiniMax PayG do not have that balance path at `A:backend/internal/service/cn_provider_balance_check_service.go:125`.
When enabled, the periodic worker refreshes selected coding and balance accounts, including unschedulable coding accounts, at `A:backend/internal/service/cn_provider_balance_check_service.go:62` and `A:backend/internal/service/cn_provider_balance_check_service.go:112`.
It separately handles supported Cline and Command Code accounts at `A:backend/internal/service/cn_provider_balance_check_service.go:233`.

| Scripted API-key account | Cell effect | Independent backend effect |
| --- | --- | --- |
| Mistral | The root branch unmounts `MistralQuotaCell`. | The lane can still read its saved wallet snapshot and holds. |
| Kimi, Zhipu, MiniMax, DeepSeek, Cline, Command Code, or OpenCode Go | The multi-protocol native quota or balance branch is unmounted. Eligibility and available probes differ by provider and mode. | Existing native window, balance, or wallet rules remain. The enabled CN worker still covers its selected providers. |
| Ollama Cloud, including an eligible legacy host | The generic branch explicitly hides the Ollama cell. | The scheduler can still read its separate snapshot. The enabled auto-refresh worker has its own due and account eligibility rules. See `A:backend/internal/service/account_scheduling_threshold_eval.go:421` and `A:backend/internal/service/ollama_cloud_usage.go:743`. |
| Official Gemini API key | The script selects the generic branch and hides native Gemini quota information. | The script replaces the general usage-service result. This analysis does not establish a separate Gemini API-key scheduler snapshot. |
| Grok API key | The script selects generic display. The dedicated Grok branch shown here is OAuth-only, so there is no Grok API-key cell to unmount. | Grok request headers can still feed its separate scheduling fields at `A:backend/internal/service/account_scheduling_threshold_eval.go:343`. |
| OpenAI or Anthropic API key | The script uses the existing generic branch. Their OAuth-only dedicated cells are not applicable. | Generic Quota state can block scheduling. Other independently eligible native features retain their own rules. |

The existing Quota UI test deliberately asserts that a scripted Kimi account hides its CN cell at `P:plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:219`.
That is evidence of current behavior, not evidence that the resulting scheduling state is fresh.

### Adopted structural design (Route 2: independent native and custom observations)

The user selected independent native and custom observations and excluded alternative shared-contract, script-replacement, and Mistral read-side host-binding designs.

- **Quota only**: Show script output beside eligible existing native views. Mistral is not an upstream platform without its plugin.
- **Mistral only**: Keep the existing Mistral cell and wallet probe.
- **Both installed**: Show both eligible observations. Keep each source's scheduling state and error owner. No plugin-name or script checks across plugins.

Preserve the native branch independently of whether a script exists.
Render the script result as a sibling rather than making `showUsageWindows` choose between sources.
Keep local statistics once and preserve viewport observation, batch caching, refresh keys, and error ownership.
Label the source so administrators can tell an official wallet from relay quota.
Retain native eligibility and security checks. Do not send relay credentials to the official billing API.
The two plugins still edit the same upstream Vue file, so patch context and both standalone applications need checks even with zero cross-plugin runtime coupling.

## Item 8: channel monitor

### Registry and account eligibility

The V1 registry accepts OpenAI, Anthropic, Gemini, Grok, Antigravity, Kimi, Zhipu, DeepSeek, MiniMax, and Ollama Cloud at `A:backend/internal/service/channel_monitor_validate.go:12`.
The frontend and database also list OpenCode Go, but this registry omits it at the inspected revision. This report does not infer that it can be created successfully.
Mistral is absent from all of those provider lists.
The registry distinguishes `probe`, `quota`, and `quota_probe` at `A:backend/internal/service/channel_monitor_validate.go:68`.
Antigravity supports quota only. Probe-capable providers also need a request adapter at `A:backend/internal/service/channel_monitor_checker.go:167`.

For quota modes the linked account must match the monitor provider at `A:backend/internal/service/channel_monitor_service.go:409`.
OpenAI accepts OAuth only. Anthropic accepts OAuth or setup token only.
The validation assumes their API-key accounts have no usable native usage channel at `A:backend/internal/service/channel_monitor_validate.go:212`.
This rejection occurs even if Quota adds a script.
Gemini, Grok, and Antigravity fall through that capability check and can reach the general usage service.
CN coding and PayG accounts have provider and target restrictions at `A:backend/internal/service/channel_monitor_validate.go:230`.
Ollama Cloud needs its separate eligibility check at `A:backend/internal/service/channel_monitor_validate.go:225`.

### Fetch, status, and display

The admin routes provide monitor creation, updates, manual checks, and history at `A:backend/internal/server/routes/admin.go:822`.
The handlers pass those operations to the monitor service at `A:backend/internal/handler/admin/channel_monitor_handler.go:324` and `A:backend/internal/handler/admin/channel_monitor_handler.go:475`.
The repository saves each quota snapshot with its history row at `A:backend/internal/repository/channel_monitor_repo.go:233`.
The aggregator supplies the latest snapshot to the admin and user views at `A:backend/internal/service/channel_monitor_aggregator.go:197` and `A:backend/internal/service/channel_monitor_aggregator.go:230`.

The fetcher loads the linked account once and dispatches to existing usage, CN quota, or CN balance services. It reads the Ollama snapshot rather than probing it at `A:backend/internal/service/channel_monitor_quota_fetcher.go:204`.
The fetcher does not implement a unified external HTTP client of its own.
Kimi, Zhipu, DeepSeek, and MiniMax take the CN branch, subject to the eligibility checks.
The fetcher caches successful observations for five minutes and failures for one minute, and joins concurrent requests at `A:backend/internal/service/channel_monitor_const.go:89` and `A:backend/internal/service/channel_monitor_quota_fetcher.go:129`.

The generic path calls `GetUsageForAccount` at `A:backend/internal/service/channel_monitor_quota_fetcher.go:237`.
Thus eligible Gemini, Grok, or Antigravity API-key accounts can execute a Quota script during monitor fetch.
The direct CN and Ollama branches do not call that service, so their scripts do not replace the monitor source.
The generic tier mapper keeps 5-hour, 7-day, 30-day, and selected native provider fields at `A:backend/internal/service/channel_monitor_quota_fetcher.go:279`.
It omits the Quota script's `one_day`, `quota_total`, and balance fields.
An empty successful `UsageInfo` becomes a successful snapshot with no tiers at `A:backend/internal/service/channel_monitor_quota_fetcher.go:266`.
The status function can then report `operational` despite having no observed quota at `A:backend/internal/service/channel_monitor_quota_fetcher.go:647`.

In quota-only mode a window at or above 90 percent or a low balance yields `degraded`.
A recognized credential error yields `failed`, a missing linked account yields `degraded`, and another fetch failure yields `error` at `A:backend/internal/service/channel_monitor_quota_fetcher.go:598` and `A:backend/internal/service/channel_monitor_quota_fetcher.go:640`.
CN quota and balance responses classify HTTP 401 and 403 as credential failures at `A:backend/internal/service/channel_monitor_quota_fetcher.go:371` and `A:backend/internal/service/channel_monitor_quota_fetcher.go:415`.
A normal quota HTTP 429 is not a credential failure and becomes `error` if the source reports failure.
For a returned `UsageInfo.error`, credential classification uses structured flags and codes, not the error text alone at `A:backend/internal/service/channel_monitor_quota_fetcher.go:622`.
Grok's explicit quota-unknown and OpenAI's quota-refresh-failed values are exceptions at `A:backend/internal/service/channel_monitor_quota_fetcher.go:610`.
In probe mode, non-success HTTP responses, including 401 and 429, produce `error` at `A:backend/internal/service/channel_monitor_checker.go:59`.
In `quota_probe` mode the probe determines status and the quota snapshot is attached separately at `A:backend/internal/service/channel_monitor_service.go:622` and `A:backend/internal/service/channel_monitor_service.go:657`.

`MonitorQuotaSnapshot` stores a list of tiers with arbitrary window and label strings, plus balance fields, in monitor history at `A:backend/internal/domain/channel_monitor_quota.go:15` and `A:backend/internal/domain/channel_monitor_quota.go:40`.
The shared frontend renders every tier and displays unknown names as text at `A:frontend/src/components/common/MonitorQuotaView.vue:10` and `A:frontend/src/components/common/MonitorQuotaView.vue:91`.
It can display two named wallet percentages, but the current model does not express each wallet's initial budget, PayG presence, lane selection, or fallback policy.
In particular, the existing Mistral probe omits zero-budget tiers, so direct tier mapping can falsely report success without a visible wallet.

Active V1 checks run only when monitoring is enabled in V1 mode at `A:backend/internal/service/channel_monitor_service.go:598`.
V2 has a separate passive aggregation path at `A:backend/internal/service/channel_monitor_v2_aggregator.go:188`.
Adding the V1 wallet adapter does not make V2 actively refresh Mistral wallets.

### Clean Mistral integration

Reuse the Mistral-owned billing probe and its identity-safe writer. Give the monitor a wallet-aware adapter over that observation.
The current `CNProviderQuotaProbeResult` can supply positive-budget bars but cannot supply all scheduler facts.
Extend the observation contract on `CNProviderQuotaProbeResult` with an immutable frozen observation pointer before the shared flight returns (never merge or read older persisted wallet snapshots to claim a fresh healthy result).
Handle stale or rejected writes, missing wallets, partial data, explicit false versus absent PayG, zero budget, expired reset, API fallback, and actual observation time.
Do not interpret a missing or empty wallet as healthy.
An official wallet observation describes the official billing target. For a custom relay, select a separately defined relay observation or report that native wallet observation is unavailable.

For V1 quota-only support, the Mistral-owned patch needs these changes:

- Add the provider and mode rules in `A:backend/internal/service/channel_monitor_const.go:64` and `A:backend/internal/service/channel_monitor_validate.go:16`.
- Validate Mistral account type, mode, and effective billing target in `A:backend/internal/service/channel_monitor_validate.go:221` and preserve the linked-platform check in `A:backend/internal/service/channel_monitor_service.go:409`.
- Add dispatch and a wallet-aware adapter in `A:backend/internal/service/channel_monitor_quota_fetcher.go:204`. Reuse `A:backend/internal/service/mistral_usage.go:153` and its identity-safe repository path.
- Extend `A:backend/internal/domain/channel_monitor_quota.go:31` and status mapping if the monitor must explain wallet availability and fallback. Preserve unknown and failure states.
- Add a forward migration after `A:backend/migrations/243_ollama_cloud_channel_monitor_provider.sql:1` for both monitor and request-template provider constraints. Add migration and service tests. Do not rewrite an applied migration.
- Add Mistral to `A:frontend/src/api/admin/channelMonitor.ts:8`, `A:frontend/src/constants/channelMonitor.ts:12`, and `A:frontend/src/components/admin/monitor/MonitorFormDialog.vue:473`. Update the monitor format, translations, quota view, and focused UI tests as the chosen wallet contract requires.
- Update the Mistral design or provider specification and its plugin tests. The implementation belongs in Mistral-owned patches, not a Quota-specific compatibility patch.

V1 scope is strictly `quota`-only. The `probe` and `quota_probe` modes are excluded because V1 probes use a separate monitor endpoint and credential rather than exercising the linked account's Vibe ACP or Vibe HTTP lane.
Existing Quota and Mistral patches both touch account UI and administration files, but the current patch inventory has no channel-monitor file hunk.
The wallet probe itself already lives in Mistral patch 5 at `P:plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch:490`.

## Item 10: default-mode contract and callers

### Exact dispatch

The original service dispatches OpenAI OAuth, Gemini, Antigravity, Grok, and Claude usage before its unsupported account-type error at `U:backend/internal/service/account_usage_service.go:403` and `U:backend/internal/service/account_usage_service.go:542`.
The composed wrapper changes that order for API-key usage at `A:backend/internal/service/account_usage_service.go:411`.

| API-key input | Composed result |
| --- | --- |
| Nonblank script | Execute the script first. Return its data or `UsageInfo.error`, with no native or default fallback. |
| No script and empty stored `base_url` | Call native usage. OpenAI, Anthropic, Mistral, and other unsupported types return the native error. Gemini, Antigravity, and Grok keep their native result or error. |
| No script and nonempty recognized official target | For Gemini, Antigravity, and Grok, call native usage first and return its error or result. Other eligible platforms start with an empty `UsageInfo`. Return it without a default remote request. |
| No script and nonempty custom target | Preserve the native result or error for the three named platforms. Otherwise start with empty usage. Validate and probe the selected target, then merge any recognized fields. |
| No script and parse-invalid or hostless nonempty target | It does not take the recognized-official shortcut. The URL validator rejects it, and the default path silently returns the existing or empty result. |

The stored `base_url` gate occurs before adaptive target selection at `A:backend/internal/service/account_usage_service.go:423`.
When that gate is nonempty and inbound routing is adaptive, the effective Chat Completions target replaces it at `A:backend/internal/service/account_usage_service.go:437`.
The official shortcut tests parsed host and the code's domain list at `A:backend/internal/service/account_usage_service.go:441` and `A:backend/internal/service/upstream_billing_probe.go:1144`.
This list is not a complete list of real official providers. It does not include the MiniMax official domain.
The shortcut is a host check, not full URL-policy validation. A parseable policy-invalid URL with a recognized hostname can take the shortcut.
The separate billing probe has its own eligibility and result semantics. Do not infer that its official-target behavior is identical from comments alone.

### Callers and observable errors

- The regular admin single route returns a native error envelope on error and a success envelope for an empty object at `A:backend/internal/handler/admin/account_handler.go:2571`.
- The batch service returns per-account failures in an error map at `A:backend/internal/service/account_usage_service.go:668`. The admin batch route returns both maps at `A:backend/internal/handler/admin/account_handler.go:2761`.
- Candy's scoped admin routes call the same batch and single methods. They replace errors with scoped generic messages at `A:backend/internal/handler/admin/custom_admin_key_statistics.go:104` and `A:backend/internal/handler/admin/custom_admin_key_statistics.go:143`.
- The monitor calls `GetUsageForAccount` and maps an error to a failed observation at `A:backend/internal/service/channel_monitor_quota_fetcher.go:237`.
- The script editor test route directly calls `ExecuteQuotaScript` at `A:backend/internal/handler/admin/account_quota_script_handler.go:88`. Local statistics methods are separate calls at `A:backend/internal/handler/admin/account_handler.go:2696` and `A:backend/internal/handler/admin/account_handler.go:2745`.
- `AccountUsageCell` calls single usage or asks the parent for a batch at `A:frontend/src/components/account/AccountUsageCell.vue:1598` and `A:frontend/src/components/account/AccountUsageCell.vue:1610`.
- `AccountsView` selects and caches batch results, stores per-account errors, and does not raise a global toast for these results at `A:frontend/src/views/admin/AccountsView.vue:810` and `A:frontend/src/views/admin/AccountsView.vue:862`.
- `accountUsageRefresh.ts` includes script and connection fields in the API-key refresh key at `A:frontend/src/utils/accountUsageRefresh.ts:76`.

On a single-request failure the cell stores a generic error at `A:frontend/src/components/account/AccountUsageCell.vue:1642`.
In the generic API-key branch, that transport error is not rendered as a banner. The cell can show local data or its empty placeholder at `A:frontend/src/components/account/AccountUsageCell.vue:697`.
The batch path also stores an error, but the same generic branch does not render it.
Other native branches have their own error displays, such as `A:frontend/src/components/account/AccountUsageCell.vue:32` and `A:frontend/src/components/account/AccountUsageCell.vue:318`.
A script failure is different because it arrives in a successful `UsageInfo.error` and the generic component displays it at `A:frontend/src/components/account/UpstreamQuotaUsage.vue:18`.
An empty successful result renders a placeholder when no local data exists, as asserted at `P:plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:258`.

The Quota Go test asserts an empty object and no error for default request failures at `P:plugins/sub2api-quota-extension/tests/test_upstream_quota_test.go:564`.
It asserts the same for a malformed target at `P:plugins/sub2api-quota-extension/tests/test_upstream_quota_test.go:601`.
For a recognized OpenAI target it checks no error, an empty error code, and no HTTP call at `P:plugins/sub2api-quota-extension/tests/test_upstream_quota_test.go:606`.
That last case does not assert equality with a complete empty `UsageInfo`.
The script dispatch test checks that a script error does not fall back at `P:plugins/sub2api-quota-extension/tests/test_quota_script_test.go:146`.
Related editor, handler, batch, repository, and build fixtures are in `P:plugins/sub2api-quota-extension/tests/test_quota_editor.test.ts:1`, `P:plugins/sub2api-quota-extension/tests/test_quota_script_handler_test.go:1`, `P:plugins/sub2api-quota-extension/tests/test_usage_batch.test.ts:1`, `P:plugins/sub2api-quota-extension/tests/test_account_repo_quota_test.go:1`, and `P:plugins/sub2api-quota-extension/tests/test_build.py:1`.

### Specification choice (Fix A adopted)

The user selected Fix A (spec-only). Update `P:.trellis/spec/backend/api-key-quota.md:10` and `P:.trellis/spec/backend/api-key-quota.md:311` to describe the official-target empty success exception.
Keep `P:.trellis/spec/backend/api-key-quota.md:81` explicit about adaptive target selection, the recognized domain list, and native Gemini, Antigravity, and Grok results and errors.
Keep the silent-default case at `P:.trellis/spec/backend/api-key-quota.md:286`.
Read the placeholder case at `P:.trellis/spec/backend/api-key-quota.md:319` as applying when the native cell has no displayable data.
This retains existing API responses and current tests with zero runtime code changes.

## Caveats and not found

This report is static source and patch analysis. No Go build, vet, test, runtime probe, frontend test, or live database check ran.
Standalone Quota has an application check. Standalone Mistral and the composed tree have patch application evidence, not execution evidence.
The proposed observation shape, unattended refresh policy, monitor status for unknown wallets, and relay policy are design work for implementation.
No shared extension point is required for the adopted independent-observations design.
