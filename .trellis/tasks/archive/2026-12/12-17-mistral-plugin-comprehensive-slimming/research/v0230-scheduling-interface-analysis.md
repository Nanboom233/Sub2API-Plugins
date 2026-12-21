# Research: quota authority and account scheduling

- Query: Does Sub2API provide a generic quota scheduling interface, and can Quota take over native scheduling?
- Scope: Static analysis of upstream v0.2.30 and all active plugin patches in build order.
- Date: 2026-12-19.

## Decision

Sub2API has common account and model eligibility functions, but no single quota authority interface or provider registry.
`OpenAIAccountScheduler` replaces an OpenAI-compatible account selector, not the quota decisions in every gateway.
`QuotaFetcher` fetches usage data, but is not a scheduling hook.
See `U:backend/internal/service/openai_account_scheduler.go:124` and `U:backend/internal/service/quota_fetcher.go:8`.

The user selected **Model Y (Route 2): independent native and custom observations**.
Because upstream Sub2API has no unified quota scheduling interface and plugins must stay independently installable, backend quota takeover (Model X) was rejected and deleted.
The UI renders eligible native quota and custom `quota_script` blocks as independent siblings while each observation retains its own backend scheduling owner.
See `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-dataflow-and-design.md`.

Mistral makes the distinction essential.
Its snapshot influences account selection and also chooses the `vibe` or `api` wallet for forwarding.
A single aggregate script result cannot replace the wallet routing information.
The previous research describes the forwarding check but does not identify its model-selection caller.
See `A:backend/internal/service/model_rate_limit.go:43`, `A:backend/internal/service/mistral.go:192`, and `A:backend/internal/service/mistral_http.go:704`.

## Sources and notation

- `U:path:line` refers to the clean [upstream v0.2.30 release](https://github.com/Wei-Shaw/sub2api/releases/tag/v0.2.30), obtained as `<tmp>/v0230`.
- `A:path:line` refers to `<tmp>/composed` after every active patch in sorted plugin and patch order.
- `P:path:line` refers to this repository or a plugin working tree.
- `P:scripts/build.py:61` discovers plugin paths. `P:scripts/build.py:81` applies each plugin's sorted patches.
- The related research is `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/v0230-structural-quota-mistral-monitor.md:1`.

## Request path and gate inventory

The following seven layers describe distinct responsibilities. They overlap in time and are not a formal upstream taxonomy.
User billing eligibility runs before account selection and is outside the upstream account quota discussed here.
For example, see `A:backend/internal/handler/openai_chat_completions.go:144` and `A:backend/internal/handler/openai_chat_completions.go:194`.
The generic gateway selects through `SelectAccountWithLoadAwareness` and then dispatches to the provider forwarder.
See `A:backend/internal/handler/gateway_handler_chat_completions.go:236` and `A:backend/internal/handler/gateway_handler_chat_completions.go:451`.

| Layer | Upstream entry or interface | Effect and extension shape |
| --- | --- | --- |
| 1. Account state and local quota | `(*Account).IsSchedulable() bool` and `(*Account).IsQuotaExceeded() bool` | Common methods enforce status, the admin switch, expiration, overload, account rate limits, temporary pauses, and local total, daily, and weekly limits. They are fixed methods, not registered quota policies. `U:backend/internal/service/account.go:224` and `U:backend/internal/service/account.go:3291`. |
| 2. Threshold snapshot | `EvaluateAccountSchedulingThreshold(*Account, map[string]int, time.Time) AccountSchedulingThresholdDecision` | A pure evaluator uses an allowed-platform list and a switch. `ApplyAccountSchedulingThreshold` can persist a temporary account pause. Anthropic Fable has a separate model-scope decision. `U:backend/internal/service/account_scheduling_threshold_eval.go:33` and `U:backend/internal/service/ratelimit_service.go:165`. |
| 3. Model and wallet scope | `(*Account).IsSchedulableForModelWithContext(context.Context, string) bool` | The common entry calls platform-specific model-scope logic. Antigravity can use remaining overage credits. Cline maps models to wallet holds. Mistral adds its lane test. This is a switch and direct calls, not a provider registry. `A:backend/internal/service/antigravity_quota_scope.go:37` and `A:backend/internal/service/model_rate_limit.go:174`. |
| 4. Other native quota gates | `shouldAutoPauseOpenAIAccountByQuota` and `shouldAutoPauseGrokAccountByQuota` | OpenAI has separate snapshot and credit-reset rules. Grok OAuth has request and token snapshot checks, a free-tier local-usage gate, and team or model cooldowns. These are direct selection checks. `U:backend/internal/service/openai_gateway_scheduling.go:491`, `U:backend/internal/service/openai_gateway_scheduling.go:561`, and `U:backend/internal/service/grok_free_quota_gate.go:83`. |
| 5. Local capacity | `CheckWindowCostSchedulability(float64)` and `CheckRPMSchedulability(int)` | The generic gateway applies local window-cost and RPM rules to Anthropic OAuth or setup-token accounts. Sticky sessions may have a different result. Concurrency, sessions, capability, model, and profit gates also constrain selection. `U:backend/internal/service/gateway_scheduling.go:1479` and `U:backend/internal/service/gateway_scheduling.go:1576`. |
| 6. Ranking and selection | `OpenAIAccountScheduler.Select(context.Context, OpenAIAccountScheduleRequest)` | This interface selects accounts for the OpenAI-compatible path. Weighted scoring can use Codex reset and quota headroom. It does not consume `apikey_quota_*` as its headroom input. Other gateways have their own selectors. `U:backend/internal/service/openai_account_scheduler.go:124`, `A:backend/internal/service/openai_account_scheduler.go:1024`, and `A:backend/internal/service/openai_account_scheduler.go:3147`. |
| 7. Forwarding and response recovery | `RateLimitService` and provider-specific forwarding calls | Upstream 402, 429, 529, and other responses can write account or model cooldowns. Mistral also chooses a wallet immediately before forwarding. `A:backend/internal/service/ratelimit_service.go:351` and `A:backend/internal/service/mistral_http.go:711`. |

The generic gateway and OpenAI-compatible gateway both call `ApplyAccountSchedulingThreshold` for lists and individual account rechecks.
See `A:backend/internal/service/gateway_scheduling.go:1700` and `A:backend/internal/service/openai_gateway_scheduling.go:1871`.
Gemini compatibility also calls the common model eligibility method, but its separate selector does not call the threshold wrapper in that path.
See `A:backend/internal/service/gemini_messages_compat_service.go:129` and `A:backend/internal/service/gemini_messages_compat_service.go:287`.

`IsRateLimited` and `IsOverloaded` read account timestamps.
The account method tests `TempUnschedulableUntil` directly.
There is no `IsTempUnschedulable` method or exported `IsModelRateLimited` method in this account path.
`IsTempUnschedulableEnabled` is a credential rule setting, not the active-pause check.
See `A:backend/internal/service/account.go:224`, `A:backend/internal/service/account.go:273`, and `A:backend/internal/service/account.go:533`.

## Threshold and snapshot behavior

The threshold allowlist contains OpenAI, Anthropic, Grok, Kimi, Zhipu, MiniMax, OpenCode Go, Command Code, and Ollama Cloud.
It excludes Mistral, Gemini, Antigravity, Kiro, DeepSeek, and Cline.
The allowlist and the subsequent switch must both admit a platform before the Quota fallback runs.
See `A:backend/internal/service/domain_constants.go:155` and `A:backend/internal/service/account_scheduling_threshold_eval.go:39`.

For an admitted platform, the evaluator first picks a qualifying native candidate.
Only when it finds none does it evaluate `apikey_quota_*` candidates.
This happens even when `quota_script` is set.
A candidate needs utilization at or above the configured threshold and a future reset.
The evaluator picks the latest reset, with utilization as a tie-breaker.
A threshold of 100 or more disables this threshold path.
See `A:backend/internal/service/account_scheduling_threshold_eval.go:47`, `A:backend/internal/service/account_scheduling_threshold_eval.go:53`, and `A:backend/internal/service/account_scheduling_threshold_eval.go:484`.

Native candidates read Codex 5h and 7d, Anthropic session and weekly, Grok header-derived utilization, and CN provider windows.
The CN reader supports 5h and weekly windows, plus monthly windows for Kimi, OpenCode Go, and Command Code.
Ollama Cloud uses its nested snapshot only for legacy-mode accounts with a successful snapshot.
Its credits mode does not create threshold candidates.
See `A:backend/internal/service/account_scheduling_threshold_eval.go:185`, `A:backend/internal/service/account_scheduling_threshold_eval.go:295`, `A:backend/internal/service/account_scheduling_threshold_eval.go:343`, `A:backend/internal/service/account_scheduling_threshold_eval.go:361`, and `A:backend/internal/service/account_scheduling_threshold_eval.go:421`.

Quota adds five candidates: 5h, 1d, 7d, 30d, and total.
The generic hard exhaustion check is separate from the threshold switch.
It reads `apikey_quota_exhausted` and the five windows, then still enforces the upstream local account limits.
A nonpositive reported balance feeds the exhaustion flag.
A saved window at 100 percent blocks when its reset is absent or future.
A newly reported exhausted window with a past reset also sets the undated exhaustion flag.
See `A:backend/internal/service/account_scheduling_threshold_eval.go:455`, `A:backend/internal/service/account.go:3294`, and `A:backend/internal/service/account_upstream_quota.go:348`.

`IsSchedulable` itself does not read Mistral, CN, Ollama, Grok, or Antigravity native snapshots.
Those sources affect selection through the other layers or through persisted account and model cooldowns.
The hard Quota check applies to supported account types, while a script itself applies only to API-key accounts.
See `A:backend/internal/service/account.go:1575`, `A:backend/internal/service/account.go:3294`, and `A:backend/internal/service/account_quota_script.go:23`.

## Scheduler projections

The scheduler stores full accounts and reduced metadata accounts.
Candidate-list cache hits use the metadata projection, while fallback and recheck paths can read fuller accounts.
See `A:backend/internal/repository/scheduler_cache.go:1485`, `A:backend/internal/service/scheduler_snapshot_service.go:222`, and `A:backend/internal/service/openai_gateway_scheduling.go:1802`.

The common projection keeps local quota fields, Anthropic windows, Codex windows, Grok usage snapshots, `model_rate_limits`, and Ollama usage.
Quota appends its scheduling keys.
The Mistral projection separately adds `allow_api_fallback` and `mistral_usage_snapshot`.
See `A:backend/internal/repository/scheduler_cache.go:1682`, `A:backend/internal/repository/scheduler_cache.go:1772`, and `A:backend/internal/repository/account_repo_mistral_quota.go:56`.

The metadata projection does not include `quota_script`, Grok `grok_sched_*`, or the flat CN threshold window keys.
Thus native-first is the evaluator's order for the account it receives, not a guarantee that each cached candidate contains every native observation.
A full-account recheck can see native fields that were absent in the initial candidate projection.
A new authority predicate must project its result or a non-secret policy flag consistently.
It cannot assume the script text is present in cached candidates.
See `A:backend/internal/repository/scheduler_cache.go:1682` and `A:backend/internal/service/openai_gateway_scheduling.go:1812`.

## Mistral selection and forwarding

The Mistral patch calls `mistralLane` from the common model rate-limit check.
An error or an empty mode makes the account ineligible for that model.
The OpenAI-compatible eligibility path and the generic gateway call this method during selection or recheck.
The advanced OpenAI candidate loop also performs a fresh eligibility check before returning an account.
See `A:backend/internal/service/model_rate_limit.go:43`, `A:backend/internal/service/openai_gateway_scheduling.go:491`, `A:backend/internal/service/gateway_scheduling.go:1327`, and `A:backend/internal/service/openai_account_scheduler.go:1745`.

The lane validates account mode and fallback configuration.
It combines the `vibe` and `api` wallet snapshots with shared, wallet, and overage cooldowns.
A zero initial budget with explicit PayG disabled blocks the wallet until reset, or for six hours from each evaluation when no future reset exists.
An exhausted percentage without a reset uses the snapshot update time plus 15 minutes when still future.
The lane returns an empty mode when all permitted choices are blocked.
When `vibe` is blocked and allowed `api` is eligible, it returns `payg`.
See `A:backend/internal/service/mistral.go:159` and `A:backend/internal/service/mistral.go:190`.

The forwarding function calls the same lane again for normal requests.
An empty mode returns `Mistral budgets are unavailable` before an upstream request.
Account tests use account settings instead of the lane check.
Both HTTP and ACP modes pass through this forwarding decision.
See `A:backend/internal/service/mistral_http.go:704` and `A:backend/internal/service/mistral_http.go:735`.

A qualifying upstream 402 can also trigger one `vibe` to `payg` retry, if fallback is allowed and no measured turn prevents it.
Response handling writes scoped wallet holds or an account rate limit, subject to pool and error-code settings.
The lane uses these holds on subsequent selections.
See `A:backend/internal/service/mistral_http.go:757` and `A:backend/internal/service/mistral.go:386`.

Therefore, a script does not suppress `mistral_usage_snapshot` at selection or at forwarding.
This is not an `IsQuotaExceeded` check.
An official wallet probe requires the official HTTPS host, but the lane reader does not repeat that host test.
A relay can therefore encounter retained native state if it exists.
Normal identity changes clear or reject stale Mistral state, but a script-only edit is not an identity change.
See `A:backend/internal/service/mistral_usage.go:43`, `A:backend/internal/service/mistral.go:206`, and `A:backend/internal/repository/account_repo_mistral_quota.go:97`.

## Writers, saves, and current gaps

| Source | Current behavior on a scripted API-key account |
| --- | --- |
| Custom script | The usage service runs the script before native dispatch. Success writes Quota state. Failure returns an error without a native fallback or a new state write. A blank or failed result does not itself clear prior quota state. `A:backend/internal/service/account_usage_service.go:411` and `A:backend/internal/service/account_upstream_quota.go:348`. |
| Default Quota probe | Without a script, eligible custom targets can use the default usage probe. Official-target and unsupported checks limit this path. A successful observation can write the same Quota state. The code has no explicit default-source authority flag. `A:backend/internal/service/account_usage_service.go:423` and `A:backend/internal/service/account_upstream_quota.go:243`. |
| CN worker | When enabled, Kimi and DeepSeek PayG balance checks and Command Code balance checks can write `TempUnschedulableUntil`. Kimi, Zhipu, and MiniMax coding probes can refresh native windows. None of these worker filters checks `quota_script`. Cline probes can write model-scoped wallet holds. `A:backend/internal/service/cn_provider_balance_check_service.go:101`, `A:backend/internal/service/cn_provider_balance_check_service.go:237`, `A:backend/internal/service/cn_provider_balance_check_service.go:328`, and `A:backend/internal/service/cline_usage.go:302`. |
| Ollama worker | When enabled and due, it refreshes the native nested snapshot regardless of a script. The normal refresh writes a snapshot, not account status or `RateLimitResetAt`. The threshold evaluator may later create a pause. An actual 429 can separately start a probe that extends an account rate-limit reset. `A:backend/internal/service/ollama_cloud_usage.go:743`, `A:backend/internal/service/ollama_cloud_usage.go:1015`, and `A:backend/internal/service/ratelimit_service_ollama_429.go:53`. |
| OpenCode Go worker | Its separate enabled worker writes its own usage snapshot without a script check. The CN quota probe separately writes the flat windows read by the threshold evaluator. These are distinct snapshots. `A:backend/internal/service/opencode_go_usage.go:591` and `A:backend/internal/service/cn_provider_quota_service.go:293`. |
| Upstream billing probe | Its enabled worker can write `upstream_billing_probe` and optionally synchronize an account rate multiplier or group data. It does not directly write an account quota pause in this path. Its rate can affect cost ranking and profit vetoes. It does not check `quota_script`. `A:backend/internal/service/upstream_billing_probe.go:361`, `A:backend/internal/service/upstream_billing_probe.go:785`, and `A:backend/internal/service/openai_profit_control.go:300`. |
| Administrator save | A script-only change clears Quota scheduling keys and only a pause whose reason starts with `apikey_quota_`. It preserves native Mistral and Ollama snapshots when identity is unchanged. It also preserves other pause reasons. `A:backend/internal/service/admin_account.go:838`, `A:backend/internal/service/admin_account.go:966`, and `A:backend/internal/repository/account_repo.go:755`. |

The default usage probe can also write `ExpiresAt` from its result.
A later script-only save preserves the current expiration unless the administrator explicitly changes it.
If `AutoPauseOnExpired` is enabled, an expired value still blocks the account.
The expiration field has no source distinction in this path, so safe takeover needs an explicit ownership rule.
See `A:backend/internal/service/account_upstream_quota.go:329`, `A:backend/internal/repository/account_repo.go:772`, and `A:backend/internal/service/account.go:224`.

Mistral's normal quota probe writes its wallet snapshot and scheduler update independently of Quota.
The CN periodic worker does not list Mistral as a target.
The current UI hides the Mistral cell when a script is present, so that cell cannot refresh an unmounted native observation.
See `A:backend/internal/repository/account_repo_mistral_quota.go:177`, `A:backend/internal/service/cn_provider_balance_check_service.go:359`, and `A:frontend/src/components/account/AccountUsageCell.vue:893`.

These facts establish partial integration, not full takeover.
Quota can block any eligible account at hard exhaustion, yet native threshold candidates, provider wallet rules, saved native pauses, and response holds remain independent.
The script does not run automatically on every scheduler evaluation.
Its results depend on usage requests and their refresh paths.
See `A:backend/internal/service/account_usage_service.go:411` and `A:frontend/src/components/account/AccountUsageCell.vue:910`.

## Adopted direction: independent observations (Route 2)

The user rejected backend quota takeover (Model X) and selected **independent observations (Route 2)**.
Quota updates the account cell display and refresh composition so native provider views and custom `quota_script` results appear as independent sibling blocks with separate labels, refresh keys, and error owners.
Native providers retain their own backend scheduling contracts, wallet routing, and response cooldowns without introducing a cross-plugin authority layer.
See `P:.trellis/tasks/12-17-mistral-plugin-comprehensive-slimming/research/followup-dataflow-and-design.md` for the frozen contract.

## Caveats and not found

This is a source analysis. No build, test, network request to a provider, or runtime scheduling experiment was run.
The patch set applied successfully in build order. The patch tool reported existing whitespace warnings in the vendor patch.
The analysis does not claim that each route invokes every gate or that every native probe is eligible for every account.
The seven layers group the relevant paths for comparison and are not an upstream-declared layer count.
