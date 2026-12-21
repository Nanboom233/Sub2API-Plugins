# Research: F245 Follow-up Evidence

- Query: Complete the F4 census, trace the F2b payload, and check F5 and F1.
- Scope: Internal source, a local binary, and the public Responses API reference.
- Date: 2026-12-20

## Source and limits

`<tmp>/v0230` is the v0.2.30 tag at commit `bbdd6de93857a7c3c1a678488f9a963ba4406896`.
`<tmp>/composed` is a copy with the 16 current patches applied in build order.
P: identifies a path in the parent repository.
The patch order comes from P:scripts/build.py:61 and P:scripts/build.py:81.
The already-built binary has no proven link to this particular composed tree.

## F4: Complete census

### Channel monitor quota fetcher

Owner: `<tmp>/composed/backend/internal/service/channel_monitor_quota_fetcher.go:63`.
The application constructs one fetcher and gives it to `ChannelMonitorService`.
See `<tmp>/composed/backend/cmd/server/wire_gen.go:360` and `<tmp>/composed/backend/internal/service/channel_monitor_service.go:81`.
Its cache and singleflight group live with that service instance.
Successful snapshots live for five minutes and failed snapshots for 60 seconds.
See `<tmp>/composed/backend/internal/service/channel_monitor_const.go:89` and `<tmp>/composed/backend/internal/service/channel_monitor_quota_fetcher.go:172`.

```go
type ChannelMonitorQuotaFetcher struct {
    usage            monitorUsageSource
    cnQuota          monitorCNQuotaSource
    cnBalance        monitorCNBalanceSource
    accounts         monitorAccountSource
    balanceThreshold float64
    mu               sync.Mutex
    cache            map[int64]monitorQuotaCacheEntry
    flight           singleflight.Group
}
```

The cache entry has `snapshot *domain.MonitorQuotaSnapshot` and `expiry time.Time`.
See `<tmp>/composed/backend/internal/service/channel_monitor_quota_fetcher.go:76`.

### Account checks and outcomes

Owner: `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service.go:225`.
`accountProbeCheck` is a Go function type.
Each run pairs a check with an account in a transient target list.
The workers finish before the run returns.
See `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service.go:194` and `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service.go:227`.

```go
type accountProbeCheck func(ctx context.Context, account *Account, threshold float64) cnBalanceCheckOutcome

type accountProbeTarget struct {
    account *Account
    check   accountProbeCheck
}

type cnBalanceCheckOutcome int

const (
    cnBalanceNoChange cnBalanceCheckOutcome = iota
    cnBalancePaused
    cnBalanceCleared
)
```

The outcome definition is at `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service.go:310`.
Its value describes one check and contributes to the run counters.

The `cnQuotaProber` contract is `QueryUsage(ctx context.Context, accountID int64) (*CNProviderQuotaProbeResult, error)`.
See `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service.go:15`.
There are two matching test doubles across the service test files.

- `fakeCNQuotaProber` has `mu sync.Mutex` and `probed []int64`.
  It records each account and returns a successful persisted result.
  Definition and method: `<tmp>/composed/backend/internal/service/cn_provider_balance_check_service_test.go:20` and `:25`.
  The tests inject it at `:60` and `:114`.
- `commandCodeBalanceProber` has `mu sync.Mutex`, `probed []int64`, and `balance float64`.
  It records each account and returns the configured balance.
  Definition and method: `<tmp>/composed/backend/internal/service/command_code_usage_test.go:369` and `:375`.
  The Command Code test injects it at `:397`.
  The Cline dispatch test also injects it at `<tmp>/composed/backend/internal/service/cline_test.go:635`.

### Monitor form and icon types

`ProviderOption` belongs to the monitor form at `<tmp>/composed/frontend/src/components/admin/monitor/MonitorFormDialog.vue:468`.
The TypeScript interface is erased at build time.
The form creates `providerOptions` as a component computed value at `:473`.

```ts
interface ProviderOption {
  value: Provider
  label: string
}
```

`CheckModeOption` belongs to the same form at `:497`.
The interface is erased at build time.
The form creates `checkModeOptions` as a component computed value at `:504`.

```ts
interface CheckModeOption {
  value: CheckMode
  label: string
  hint: string
  disabled: boolean
}
```

`IconData` belongs to the icon component at `<tmp>/composed/frontend/src/components/user/monitor/ProviderIcon.vue:31`.
The interface is erased at build time.
The component uses it for `PROVIDER_ICONS` inside script setup at `:38`.

```ts
interface IconData {
  paths: string[]
}
```

### UsageInfo and window records

Owner: `<tmp>/composed/backend/internal/service/account_usage_service.go:224`.
`AccountUsageService` returns this usage response to account and monitor callers.
Its lifetime follows the response and any caller cache.
See `<tmp>/composed/backend/internal/service/account_usage_service.go:593` and `<tmp>/composed/backend/internal/service/channel_monitor_quota_fetcher.go:42`.
The complete fields and JSON tags follow.

```go
type UsageInfo struct {
    Source                  string                             `json:"source,omitempty"`
    UpdatedAt               *time.Time                         `json:"updated_at,omitempty"`
    FiveHour                *UsageProgress                     `json:"five_hour"`
    SevenDay                *UsageProgress                     `json:"seven_day,omitempty"`
    SevenDaySonnet          *UsageProgress                     `json:"seven_day_sonnet,omitempty"`
    SevenDayFable           *UsageProgress                     `json:"seven_day_fable,omitempty"`
    GeminiSharedDaily       *UsageProgress                     `json:"gemini_shared_daily,omitempty"`
    GeminiProDaily          *UsageProgress                     `json:"gemini_pro_daily,omitempty"`
    GeminiFlashDaily        *UsageProgress                     `json:"gemini_flash_daily,omitempty"`
    GeminiSharedMinute      *UsageProgress                     `json:"gemini_shared_minute,omitempty"`
    GeminiProMinute         *UsageProgress                     `json:"gemini_pro_minute,omitempty"`
    GeminiFlashMinute       *UsageProgress                     `json:"gemini_flash_minute,omitempty"`
    AntigravityQuota        map[string]*AntigravityModelQuota  `json:"antigravity_quota,omitempty"`
    AntigravityQuotaGroups  []*AntigravityQuotaGroup           `json:"antigravity_quota_groups,omitempty"`
    GrokRequestQuota        *xai.QuotaWindow                    `json:"grok_request_quota,omitempty"`
    GrokTokenQuota          *xai.QuotaWindow                    `json:"grok_token_quota,omitempty"`
    GrokRetryAfterSeconds   *int                                `json:"grok_retry_after_seconds,omitempty"`
    GrokEntitlementStatus   string                              `json:"grok_entitlement_status,omitempty"`
    GrokQuotaSnapshotState  string                              `json:"grok_quota_snapshot_state,omitempty"`
    GrokLastQuotaProbeAt    string                              `json:"grok_last_quota_probe_at,omitempty"`
    GrokLastHeadersSeenAt   string                              `json:"grok_last_headers_seen_at,omitempty"`
    GrokLastStatusCode      int                                 `json:"grok_last_status_code,omitempty"`
    GrokFreeTokenLimit      int64                               `json:"grok_free_token_limit,omitempty"`
    GrokLocalUsage          *WindowStats                        `json:"grok_local_usage,omitempty"`
    GrokLocalUsage24h       *WindowStats                        `json:"grok_local_usage_24h,omitempty"`
    GrokLocalUsage7d        *WindowStats                        `json:"grok_local_usage_7d,omitempty"`
    GrokLocalUsageMonthly   *WindowStats                        `json:"grok_local_usage_monthly,omitempty"`
    ThirtyDay               *UsageProgress                     `json:"thirty_day,omitempty"`
    OneDay                  *UsageProgress                     `json:"one_day,omitempty"`
    QuotaTotal              *UsageProgress                     `json:"quota_total,omitempty"`
    Balance                 *float64                            `json:"balance,omitempty"`
    BalanceUnit             string                              `json:"balance_unit,omitempty"`
    GrokBilling             *xai.BillingSummary                 `json:"grok_billing,omitempty"`
    SubscriptionTier        string                              `json:"subscription_tier,omitempty"`
    SubscriptionTierRaw     string                              `json:"subscription_tier_raw,omitempty"`
    AntigravityQuotaDetails map[string]*AntigravityModelDetail `json:"antigravity_quota_details,omitempty"`
    AICredits               []AICredit                          `json:"ai_credits,omitempty"`
    ModelForwardingRules    map[string]string                   `json:"model_forwarding_rules,omitempty"`
    IsForbidden             bool                                `json:"is_forbidden,omitempty"`
    ForbiddenReason         string                              `json:"forbidden_reason,omitempty"`
    ForbiddenType           string                              `json:"forbidden_type,omitempty"`
    ValidationURL           string                              `json:"validation_url,omitempty"`
    NeedsVerify             bool                                `json:"needs_verify,omitempty"`
    IsBanned                bool                                `json:"is_banned,omitempty"`
    NeedsReauth             bool                                `json:"needs_reauth,omitempty"`
    ErrorCode               string                              `json:"error_code,omitempty"`
    Error                   string                              `json:"error,omitempty"`
}
```

The direct window records and their nested records are below.
The first four definitions are at `<tmp>/composed/backend/internal/service/account_usage_service.go:162` through `:196`.
The last definition is at `<tmp>/composed/backend/internal/pkg/xai/quota.go:26`.

```go
type WindowStats struct {
    Requests       int64   `json:"requests"`
    Tokens         int64   `json:"tokens"`
    Cost           float64 `json:"cost"`
    StandardCost   float64 `json:"standard_cost"`
    UserCost       float64 `json:"user_cost"`
    UpstreamErrors *int64  `json:"upstream_errors,omitempty"`
}

type UsageProgress struct {
    Utilization        float64      `json:"utilization"`
    UtilizationUnknown bool         `json:"utilization_unknown,omitempty"`
    ResetsAt           *time.Time   `json:"resets_at"`
    RemainingSeconds   int          `json:"remaining_seconds"`
    WindowStats        *WindowStats `json:"window_stats,omitempty"`
    UsedRequests       int64        `json:"used_requests,omitempty"`
    LimitRequests      int64        `json:"limit_requests,omitempty"`
}

type AntigravityQuotaGroup struct {
    Key         string                    `json:"key"`
    Name        string                    `json:"name"`
    Description string                    `json:"description,omitempty"`
    Windows     []*AntigravityQuotaWindow `json:"windows"`
}

type AntigravityQuotaWindow struct {
    Window      string     `json:"window"`
    Utilization float64    `json:"utilization"`
    ResetsAt    *time.Time `json:"resets_at"`
}

type QuotaWindow struct {
    Limit     *int64 `json:"limit,omitempty"`
    Remaining *int64 `json:"remaining,omitempty"`
    ResetUnix *int64 `json:"reset_unix,omitempty"`
    ResetAt   string `json:"reset_at,omitempty"`
}
```

The other local record definitions are at `<tmp>/composed/backend/internal/service/account_usage_service.go:199`, `:205`, and `:217`.

### Non-stream drain and Decisions writer

Owner: `<tmp>/composed/backend/internal/handler/gateway_nonstream_drain.go:25`.
The handler creates the tracker for one eligible non-stream request.
Only that handler goroutine uses it.
Its deferred cleanup cancels the slot context, logs an unbilled result when applicable, and stops the drain.
See `:44`, `:54`, and `:55`.

```go
type nonStreamDrainTracker struct {
    drain      *service.NonStreamDisconnectDrain
    reqLog     *zap.Logger
    forwarded  bool
    billable   bool
    account    *service.Account
    err        error
    returnedAt time.Time
}
```

Owner and complete signature: `<tmp>/composed/backend/internal/handler/gemini_decisions_handler.go:397`.
The method runs for one accepted Decisions response in the gateway handler.

```go
func (h *GatewayHandler) writeSystemOneDecisions(c *gin.Context, req decisionsRequest, account *service.Account, result *service.GeminiDecisionsForwardResult)
```

It selects `UpstreamModel` or falls back to `Model`.
It translates the body with the question types and input, cache-read, and output token counts.
A safety block returns HTTP 400.
Another translation error records the upstream error and returns HTTP 502.
Success writes the translated JSON with the upstream status.
See `:398` through `:415`.

## F2b: Candy request and upstream handling

### Exact request shape

`codexTurn` constructs the first request in `<tmp>/composed/backend/internal/codexeval/codex.go:131`.
The first `input` item has this shape, as defined at `:57` and `:188`.
The first placeholder represents a generated item value.
The ellipsis represents the embedded tool array contents.

```text
{"type":"additional_tools","id":"<generated>","role":"developer","tools":[...]}
```

It is an input item with its own type.
It is not a message and is not a top-level request field.
It has no `content` or internal message metadata.
The embedded tool array has three namespace declarations.
They contain custom and function tools.
See `<tmp>/composed/backend/internal/codexeval/data/codex_context.json:2`, `:158`, and `:184`.

The request has these top-level fields, including zero values without `omitempty`.
The exact declaration is at `<tmp>/composed/backend/internal/codexeval/codex.go:92`.
The values are assigned at `:163`.

| Field | Value | Public API comparison |
| --- | --- | --- |
| `model` | Caller-selected model | Documented |
| `stream` | `true` | Documented |
| `input` | One `additional_tools` item and six `message` items | Both item types are documented |
| `tool_choice` | `auto` | Documented |
| `parallel_tool_calls` | `false` | Documented |
| `reasoning` | `context` is `all_turns` and nonempty `effort` is optional | Documented with model restrictions |
| `store` | `false` | Documented |
| `include` | Contains `reasoning.encrypted_content` | Documented as a legacy compatible value |
| `prompt_cache_key` | Generated cache key | Documented |
| `text` | `verbosity` is `low` | Documented |
| `client_metadata` | Codex correlation object | Not in the public create-request schema |

The six messages are the base developer message, three embedded developer context messages, and two user messages.
See `<tmp>/composed/backend/internal/codexeval/codex.go:150` and `:194`.
Each message has `type`, `id`, `role`, `content`, and `internal_chat_message_metadata_passthrough`.
Each content part is `input_text` plus `text`.
See `:57` and `:199`.
The public input-message schema lists content, role, status, and type.
It does not list a new developer or user message `id` or the internal metadata field.

The current [OpenAI Responses reference](https://developers.openai.com/api/reference/resources/responses/methods/create) documents `additional_tools` and namespace tools.
The [tool search guide](https://developers.openai.com/api/docs/guides/tools-tool-search) also shows the developer `additional_tools` input item.
The [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning) documents `all_turns` only for supported models.
These sources do not establish that the exact unmodified Candy request succeeds with an official API key.
No live request to the official API was made.

The three schema-absent fields are top-level `client_metadata`, message `internal_chat_message_metadata_passthrough`, and generated new-message `id`.
`additional_tools` and its declarations are documented in the public OpenAI Responses API reference, and `reasoning.context` (`all_turns`) is documented for supported models.
The public schema does not prove that the official endpoint rejects the three undocumented fields.
By owner decision, Item 7 changes headers and SIWC state gating only and keeps the captured Candy evaluation payload unmodified.
Do not claim an observed HTTP rejection or live official payload acceptance without a live response.

### Upstream and composed routing

The upstream v0.2.30 tree does not define `stripCodexAdditionalToolsFromResponsesBody`.
The composed tree defines it in `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:466`.
It removes each `additional_tools` input item, top-level `tools`, and top-level `tool_choice`.
Only `prepareCodexAnthropicRequest` calls it at `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:957`.
The Anthropic and Gemini conversions call that preparation function.
See `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:492` and `:583`.
The OpenAI Responses path does not call this helper.

The upstream tree contains other additional-tools code and tests.
`<tmp>/v0230/backend/internal/service/openai_codex_transform.go:1741` normalizes declaration IDs and matching references.
It does not remove the carrier.
`<tmp>/v0230/backend/internal/service/openai_ws_additional_tools_ids_test.go:50` checks that API-key compatibility preserves those IDs.
The OAuth HTTP case compacts them at `:60`.
The API-key bridge assertion at `:113` checks the compact form is absent.
It does not prove an official OpenAI server accepted the request.

The native gateway sends default API-key Responses traffic to `api.openai.com/v1/responses`.
It sends OAuth traffic to `chatgpt.com/backend-api/codex/responses`.
See `<tmp>/v0230/backend/internal/service/openai_gateway_forward.go:1520` and `:1575`.
An API-key forward test records the `additional_tools` item and both namespace declarations in the outgoing body.
See `<tmp>/v0230/backend/internal/service/openai_responses_namespace_forward_test.go:92`.
The native gateway can adapt custom tools in API-key passthrough requests.
See `<tmp>/v0230/backend/internal/service/openai_gateway_passthrough.go:65` and `:234`.
Thus its output depends on the request and gateway path.
The test uses a recorder and does not establish remote acceptance.

The separate Grok adapter removes the carrier and promotes its tools.
See `<tmp>/v0230/backend/internal/service/openai_gateway_grok.go:824`.
That is an xAI path, not the Candy OpenAI API-key path.
The native OAuth compatibility path also removes internal message metadata.
See `<tmp>/v0230/backend/internal/service/openai_gateway_request_body.go:1730` and `:2000`.

Candy uses `SendCodexEvaluation` directly, outside the user gateway.
See `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:230`.
For default OpenAI OAuth it selects the ChatGPT Codex Responses endpoint.
See `:275` and `<tmp>/composed/backend/internal/service/account_test_service.go:47`.
Candy sets the Lite header, so this path forces `store=false` and skips non-Lite normalization.
See `<tmp>/composed/backend/internal/codexeval/codex.go:183` and `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:293`.

For an OpenAI API-key account that selects Responses, the default base is the official OpenAI API.
The service serializes the payload and runs only the conditional DeepSeek normalizer.
For a normal OpenAI account that normalizer returns the body unchanged.
It then sends that body with the selected model and the forwarded Codex headers.
See `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:309`, `:331`, `:347`, and `:373`.
See also `<tmp>/composed/backend/internal/service/openai_gateway_request_body.go:233`.
This path has no additional-tools stripping or public-schema projection.

If the account selects Chat Completions, the service converts the request before sending.
See `<tmp>/composed/backend/internal/service/account_codex_eval_service.go:341` and `:358`.
The converter promotes tools from `additional_tools` and converts messages and tool definitions.
See `<tmp>/composed/backend/internal/pkg/apicompat/chatcompletions_responses_bridge.go:45` and `:104`.
The existing conversion test covers custom, function, and namespace tools at `<tmp>/composed/backend/internal/pkg/apicompat/chatcompletions_responses_bridge_additional_tools_test.go:12`.

## F5: Binary startup and teardown

The Darwin arm64 executable at P:dist/build/darwin-arm64/sub2api-plugins-v0.2.30-darwin-arm64 started with isolated temporary home and data directories.
It used a loopback listener with port zero, so the operating system chose an ephemeral port.
The process had a 12-second deadline that sent SIGTERM.
The setup status request had a three-second timeout.
It returned HTTP 200 with `needs_setup: true` and `step: welcome`.
The binary exited with status 143 after SIGTERM.
The test directory had no files and the selected port had no listener after exit.

To repeat the check, use an empty temporary working directory and empty `HOME` and `DATA_DIR` directories.
Set `SERVER_HOST` to the loopback address and `SERVER_PORT` to `0` in a clean environment.
Read the selected port from the process socket list because the setup log shows port zero.
Request `/setup/status` with a short timeout.
Send SIGTERM by the deadline and collect the child process exit status.
Check the test directories and the selected port after exit.

The result proves setup-mode startup, HTTP service, process termination, and listener release.
It does not prove graceful application teardown or main-server plugin cleanup.
Setup mode calls `ListenAndServe` directly without a signal handler or `Shutdown`.
See `<tmp>/composed/backend/cmd/server/main.go:78` and `:98`.
The setup status route is at `<tmp>/composed/backend/internal/setup/handler.go:22`.
Normal mode registers SIGTERM, stops Candy inspection, shuts down HTTP, and defers application cleanup.
See `<tmp>/composed/backend/cmd/server/main.go:152` and `:181`.
Normal mode also initializes PostgreSQL and Redis before serving.
See `<tmp>/composed/backend/cmd/server/wire_gen.go:35` and `<tmp>/composed/backend/internal/repository/ent.go:104`.
Its `/health` route is at `<tmp>/composed/backend/internal/server/routes/common.go:10`.
Therefore, this zero-database setup-mode run cannot verify the normal-mode event-loop teardown.

## F1: Gemini passive refresh

No additional watcher or key is necessary for the current composed implementation.
`buildAccountUsageRefreshKey` includes `last_used_at` in the native Gemini key.
For API-key accounts, it includes that native key only for Gemini accounts without a quota script.
See `<tmp>/composed/frontend/src/utils/accountUsageRefresh.ts:76` and `:106`.
Thus a `last_used_at` change invalidates the passive Gemini key without changing the key of a scripted account by itself.
Other changes such as `updated_at` still have their existing effects.

The existing component watcher observes this one key.
For API-key accounts it invalidates the cache and requests a forced parent batch or a fresh local request.
See `<tmp>/composed/frontend/src/components/account/AccountUsageCell.vue:990` and `:1885`.
The parent uses the same key to reject stale batch responses.
See `<tmp>/composed/frontend/src/views/admin/AccountsView.vue:851` and `:878`.
The static tests cover Gemini key invalidation with unchanged `updated_at` and stability for a scripted account.
See P:plugins/sub2api-quota-extension/tests/test_usage_cell.test.ts:48.
Those tests were inspected, not run in this research task.
This design follows P:.trellis/spec/frontend/hook-guidelines.md:54 and P:.trellis/spec/frontend/state-management.md:79.

## Caveats / Not Found

- The public API field comparison is a schema assessment, not a live OpenAI acceptance test.
- The binary smoke did not start the normal application or check its cleanup path.
- No Go build, Go test, or project build command was run.

## F1/F3 Addendum

The lookup uses v0.2.30 and the 16 current patches in build order.
The complete declaration is at `<tmp>/f13-lookup/backend/internal/service/cn_provider_quota_service.go:73`.

```go
type CNProviderQuotaService struct {
	accountRepo  AccountRepository
	proxyRepo    ProxyRepository
	httpUpstream HTTPUpstream
	cfg          *config.Config
	flight       singleflight.Group
}
```

`NewCNProviderQuotaService` constructs the service through `ProvideCNProviderQuotaService`.
The application creates one instance and shares it with the admin handler, balance checker, and channel monitor quota fetcher.
The instance and its `flight` group live with the application.
See `<tmp>/f13-lookup/backend/internal/service/wire.go:312` and `<tmp>/f13-lookup/backend/cmd/server/wire_gen.go:234`, `:352`, and `:360`.

`APIKeyQuotaSchedulingExtraKeys` contains these strings in this order:

```text
apikey_quota_exhausted
apikey_quota_balance_exhausted
apikey_quota_5h_used_percent
apikey_quota_5h_reset_at
apikey_quota_1d_used_percent
apikey_quota_1d_reset_at
apikey_quota_7d_used_percent
apikey_quota_7d_reset_at
apikey_quota_30d_used_percent
apikey_quota_30d_reset_at
apikey_quota_total_used_percent
apikey_quota_total_reset_at
```

`APIKeyQuotaManagedExtraKeys` contains `apikey_usage_unsupported_identity` first, followed by all 12 scheduling keys above in that order.
See `<tmp>/f13-lookup/backend/internal/service/account_upstream_quota.go:18` and `:36`.

`mistralQuotaCleanupSQL("extra")` produces this exact SQL expression:

```sql
(SELECT CASE WHEN _h.h = '{}'::jsonb THEN _c.c - 'model_rate_limits' ELSE jsonb_set(_c.c, '{model_rate_limits}'::text[], _h.h, true) END FROM LATERAL (SELECT (extra) AS e) _raw CROSS JOIN LATERAL (SELECT (CASE WHEN jsonb_typeof(_raw.e) = 'object' THEN _raw.e ELSE '{}'::jsonb END) - 'mistral_usage_snapshot' AS c) _c CROSS JOIN LATERAL (SELECT CASE WHEN jsonb_typeof(_c.c -> 'model_rate_limits') = 'object' THEN (_c.c -> 'model_rate_limits') - ARRAY['mistral:shared', 'mistral:vibe', 'mistral:api', 'mistral:overage']::text[] ELSE '{}'::jsonb END AS h) _h)
```

The SQL removes `mistral_usage_snapshot` and the four listed `model_rate_limits` scopes.
It removes `model_rate_limits` when no scopes remain and treats a non-object input as an empty object.
It does not remove the API-key managed quota keys.
See `<tmp>/f13-lookup/backend/internal/repository/account_repo_mistral_quota.go:19`, `:24`, and `:48`.
The scope list is at `<tmp>/f13-lookup/backend/internal/service/mistral_usage.go:26`.
