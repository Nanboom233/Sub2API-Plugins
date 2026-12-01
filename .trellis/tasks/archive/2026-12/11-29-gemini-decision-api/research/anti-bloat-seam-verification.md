# Decisions: minimum integration requirements

Source: pristine Sub2API `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`.
The temporary clone had no local changes. All source references below use paths relative to that clone.
This review does not change upstream code.

Scope: native `POST /v1beta/decisions` for Gemini Developer API-key and custom-relay accounts.
Exclude OAuth, Code Assist, Vertex, Antigravity aliases, OpenAI Decisions, and System One conversion.

## 1. Missing prices produce zero-cost gateway billing

`backend/internal/service/pricing_service.go:1288` starts `GetModelPricing`.
It tries deterministic candidates at lines 1300–1303, family matching at 1305–1308, and GPT fallback at 1310–1313.
Line 1315 returns `nil` if these checks fail.
The family table at lines 1555–1570 contains Claude families, not a generic Gemini family.
Unmatched family lookup returns `nil` at lines 1633–1634.
Thus, `gemini-decision-1` does not inherit another Gemini model price.

`buildModelLookupCandidates` at line 1376 includes the literal name, the name without `models/`, and its last path segment.
`extractBaseName` at lines 1493–1508 removes date and colon segments. It does not remove the final `-1`.

The bundled file is `backend/resources/model-pricing/model_prices_and_context_window.json`.
It is not a bundled file named `model_pricing.json`.
The bundle has explicit Gemini entries, including `gemini-2.0-flash` at line 1315.
It has no Decisions entry or generic Gemini fallback.
`backend/internal/config/config.go:2447` identifies this bundled fallback path.
`pricing_service.go:1855–1856` identifies the runtime `model_pricing.json` path.
`mergeFallbackPricingData` at lines 1168–1196 merges missing bundled entries into dynamic data.
`useFallbackPricing` at lines 1228–1248 copies and loads the bundle when needed.

`backend/internal/service/billing_service.go:1541` calls the billing price lookup.
Dynamic lookup occurs at lines 1564–1565. Fallback lookup occurs at lines 1607–1615.
Line 1618 returns `ErrModelPricingUnavailable` when neither source supplies a price.
`getFallbackPricing` has specific Gemini branches at lines 1228–1251, but no generic Gemini branch.
The function returns `nil` at line 1473.

This error does not stop gateway billing.
`backend/internal/service/gateway_usage_billing.go:1306` calls `CalculateTokenCostForRequest`.
Lines 1318–1320 contain the decisive behavior:

```go
if err != nil {
    logger.LegacyPrintf("service.gateway", "Calculate cost failed: %v", err)
    return &CostBreakdown{ActualCost: 0}
}
```

`RecordUsage` enters the shared billing path at line 660.
That path selects the model and calculates cost at lines 802–813.
It creates the usage log at lines 843–846 and applies billing at lines 881–893.
Missing prices therefore produce a warning and zero-cost billing, not a returned pricing failure.
`billableModelWithFallback` at lines 1122–1136 retains the original model when all alternatives lack prices.

The TypeSafe precedent requires two pieces:

- `billing_service.go:797–801` registers `fallbackPrices["jev-latest"]` with an input price and zero output price.
- Lines 1167–1168 explicitly select that entry in `getFallbackPricing`.

There is no general exact-map lookup in `getFallbackPricing`.
A one-line map insertion alone does not activate the price.
`HasIdentifiedTokenPricing` does inspect the map at lines 1536–1537, so the map still has a separate purpose.

Configured prices provide another valid source.
`backend/internal/service/model_pricing_resolver.go:78–104` selects group or channel configuration before the base price.
Lines 171–178 permit a missing base price.
Lines 228–230 create a price object for explicit token overrides when the base price is absent.

**Keep:** One working default price source for correct billing without operator configuration.
For a hardcoded fallback, use both the exact selection branch and the map entry.
Use the settled Decisions rate from the task specification. Do not derive it from another Gemini model.

**Cut:** Generic Gemini fallback, substitute model names, duplicate price sources, and an ineffective map-only insertion.
If configuration is the only price source, document that missing configuration causes zero-cost billing.

## 2. Existing middleware mostly supports the body model

`backend/internal/server/routes/gateway.go:358–367` applies the following middleware in order.

| Middleware | Existing behavior for Decisions | Minimum change |
| --- | --- | --- |
| `bodyLimit` | Applies `cfg.Gateway.MaxBodySize`, defined at lines 31–33. | None for the current limit. |
| `clientRequestID` | Validates or creates an ID and continues. | None. |
| `opsErrorLogger` | Wraps the response writer and records the final result. | None. |
| `endpointNorm` | Retains the unknown inbound path. | None for inbound metadata. |
| `APIKeyAuthWithSubscriptionGoogle` | Checks API-key access, IP rules, and subscription state. | None. |
| `groupModelAllowlist` | Reads the body model when URL parameters are empty. | None. |
| `rejectConflictingFields` | Reads and restores the POST body, then checks duplicate fields. | None. |
| `compositeGeminiTarget` | Reads URL model parameters only. It skips Composite model resolution when both are empty. | Add a narrow body-model fallback. |
| `requireGroupGoogle` | Checks group assignment, not the model parameter. | None. |

The `/v1beta` default is **256 MiB**, from `backend/internal/config/config.go:2629`.
The 32 MiB text default at line 2635 belongs to the text-route selector at `gateway.go:36–48`.
The `/v1beta` group uses `bodyLimit` directly. An entry in `textBodyRoutes` alone cannot change its limit.

Exact supporting locations:

- `backend/internal/server/middleware/client_request_id.go:19–45`: request ID handling.
- `backend/internal/handler/ops_error_logger.go:1077–1092`: response logging wrapper.
- `backend/internal/handler/endpoint.go:124–125`: unknown inbound paths return unchanged.
- `endpoint.go:282–292`: inbound endpoint context assignment.
- `backend/internal/server/middleware/api_key_auth_google.go:25`: Google-compatible API-key middleware entry.
- `backend/internal/server/middleware/group_model_allowlist.go:55–65`: body fallback after empty parameters.
- The same file, lines 112–123: `requestmodel.FromBodyCandidates` and body restoration.
- `backend/internal/server/middleware/request_field_conflict.go:34–68`: POST body check and restoration.
- The same file, lines 83–84: Google error format for `/v1beta`.
- `backend/internal/pkg/requestmodel/requestmodel.go:46–74`: top-level body-model extraction.
- The same file, lines 86 and 108: route-aware body extraction and model path selection.
- `backend/internal/server/middleware/middleware.go:143–159`: group assignment check.

`gateway.go:636` calls `compositeGeminiModelFromParams`.
That helper returns an empty string at lines 672–686 when URL parameters are absent.
The caller then defaults the platform to Gemini at lines 648–649.
Authentication still works, but configured Composite model routing does not run.

For Decisions only, read and restore the body when the parameter model is empty.
Use `requestmodel.FromBodyForRoute`, not a second model parser.
The new handler must use the resolved upstream model and update the root body model when mapping changes it.
The public model allowlist remains before this rewrite.
If the owner excludes Composite groups explicitly, this routing edit can be omitted.
The current account-type scope alone does not establish that exclusion.

`endpoint.go:236–240` maps Gemini upstream operations to `/v1beta/models`, except explicit-cache operations.
Add a Decisions case for accurate upstream endpoint metadata.
This requires a small endpoint change, not new middleware.

**Keep:** The POST route, correct upstream endpoint metadata, and the narrow Composite body fallback when Composite groups remain supported.
Choose any smaller body limit explicitly at the actual route.

**Cut:** New authentication middleware, duplicate model parsing, allowlist rewrites, conflict-check rewrites, and an ineffective text-route-list edit.

## 3. An account-type predicate excludes Vertex and OAuth

`backend/internal/service/vertex_service_account.go:62–70` contains the exact distinction:

```go
func (a *Account) IsVertexServiceAccount() bool {
    return a != nil && a.Type == AccountTypeServiceAccount
}

func (a *Account) IsVertexAPIKey() bool {
    return a.IsVertexServiceAccount() && a.Platform == PlatformGemini &&
        strings.TrimSpace(a.GetCredential("auth_mode")) == vertexAuthModeAPIKey
}
```

`vertexAuthModeAPIKey` is `"apikey"` at line 33.
Vertex Express API-key accounts therefore use `type=serviceaccount`, not `type=apikey`.
Service-account JSON uses `service_account_json` or `service_account` at lines 123–135.
The Vertex API-key path supports Express requests without a project at lines 344–346.

`backend/internal/service/account.go:276–278` checks the Gemini platform.
Lines 257–258 identify OAuth and setup-token types.
`GeminiOAuthType` at lines 321–329 uses `oauth_type`, with a legacy `project_id` Code Assist fallback.
`IsGeminiCodeAssist` at lines 337–345 identifies Code Assist.
`backend/internal/service/gemini_messages_compat_service.go:1193–1198` separates direct OAuth from the project-wrapped Code Assist path.
Both remain outside Decisions scope.
Antigravity has another platform value, so a Gemini platform check excludes it.

Use this eligibility predicate:

```go
a != nil && a.Platform == PlatformGemini && a.Type == AccountTypeAPIKey
```

The forwarder must still check the API-key credential before the request.
`IsGeminiThirdPartyAPIKey` at `account.go:356–358` is unsuitable because it excludes official Developer API accounts.
A misconfigured `type=apikey` account with a Vertex URL does not become a recognized Vertex account.
Do not infer relay internals through hostname probes or new flags.

`backend/internal/service/gateway_scheduling.go:100` accepts excluded account IDs.
The scheduler prefers OAuth for Gemini at line 218.
The non-load path passes exclusions at lines 164–172.
The load-aware path checks exclusions at lines 238–243.
Its platform test at lines 1148–1158 does not enforce the Decisions account-type rule.

Selecting and rejecting ten ineligible accounts can exhaust the switch budget before the eligible account appears.
Use the existing exclusion mechanism before selection.
`GeminiExplicitCacheExclusions` at `backend/internal/service/gemini_cached_content.go:1216–1232` provides the local pattern:
list schedulable Gemini accounts, evaluate an eligibility predicate, and return excluded IDs.
Use the same effective group as the scheduler when group fallback applies.
The scheduler resolves that group through `checkClaudeCodeRestriction` at `gateway_scheduling.go:115–119`.

Keep eligibility exclusions separate from `FailedAccountIDs`.
Pass their union to each selection call.
Do not increment switch counters or mutate account health for an eligibility exclusion.
Retain eligibility exclusions when failover state resets.
Recheck the hydrated account before forwarding because account settings can change.

Do not reuse `IsGeminiExplicitCacheAccount` at `gemini_cached_content.go:140–160`.
It admits Vertex service accounts and requires relay cache opt-in. Both rules differ from Decisions.

**Keep:** The three-part predicate, preselection exclusions, effective-group consistency, and a final account check.

**Cut:** New DB columns, capability toggles, hostname detection, redundant Vertex predicates, and rejection loops that consume failover attempts.

## 4. New service and handler files need no legacy Gemini edits

A new file in `package service` can use private package functions and receiver methods.
`ForwardDecisions` can use the existing `GeminiMessagesCompatService` fields without a new constructor.
It requires **zero edits to `gemini_messages_compat_service.go`**.

The following references are in that file unless another file is named:

| Helper | Source line | Constraint |
| --- | --- | --- |
| `validateUpstreamBaseURL` | 479 | Retain the existing URL policy. |
| `checkErrorPolicyInLoop` | 1632 | Returns the checked policy and rebuilt response body. |
| `finalErrorPolicy` | 1653 | Reuse the checked result to avoid duplicate policy effects. |
| `geminiMaxAttemptsPerAccount` | 1684 | Reuse the attempt limit. |
| `shouldRetryGeminiUpstreamError` | 1691 | Existing retry-status rules apply. |
| `shouldFailoverGeminiUpstreamError` | 1711 | Existing failover-status rules apply. |
| `skippedErrorPolicyFailoverError` | 1724 | Retain established policy behavior. |
| `writeGeminiNativeUpstreamError` | 1824 | Existing native error helper. |
| `recordGeminiNativeUpstreamError` | 1852 | Existing native error record helper. |
| `sleepGeminiBackoff` | 1875 | Uses `time.Sleep`, not a context-aware wait. |
| `writeGoogleError` | 2539 | Existing Google error envelope. |
| `handleUpstreamTransportError` | `gemini_upstream_transport_error.go:27` | Returns cancellation unchanged. It does not write a response. |
| `appendOpsUpstreamError` | `ops_upstream_context.go:490` | Existing operations error context. |
| `ReadUpstreamResponseBody` | `upstream_response_limit.go:49` | Existing bounded response reader. |

`copyFilteredResponseHeaders` does **not** exist.
The actual primitive at `gemini_messages_compat_service.go:2860` is:

```go
responseheaders.WriteFilteredHeaders(c.Writer.Header(), resp.Header, s.responseHeaderFilter)
```

Use a short Decisions request/retry loop around these helpers.
Do not extract a general forwarding executor to add one endpoint.
If immediate cancellation during backoff is required, use a small context-aware wait.
Do not claim that `sleepGeminiBackoff` already provides that behavior.

Do not call `ForwardNative` or `handleNativeNonStreamingResponse` at line 2826.
Their generation-response normalization and signal checks belong to generation requests.
`extractGeminiUsage` at line 3102 reads `usageMetadata`.
Decisions uses snake-case fields such as `usage.total_input_tokens`.
The Decisions forwarder must parse its own usage and retain the native response.

A new file in `package handler` can define `GatewayHandler.GeminiV1BetaDecisions` and use existing private handler helpers.
The separate System One handler provides the same file-organization pattern.
No edit to `gemini_v1beta_handler.go` is required.
Add one route registration, endpoint metadata, and the narrow Composite change described above.
No `wire.go`, `wire_gen.go`, or dependency-constructor change is necessary.

### Existing text controls silently miss Decisions fields

`backend/internal/service/content_moderation_input.go:44–45` extracts Gemini `contents`.
The unknown-protocol fallback at line 54 tries Responses input, messages, and contents, but does not cover questions.
`content_moderation.go:980–989` permits an empty extracted input without a moderation request.

`backend/internal/service/prompt_snapshot.go:91–92` selects the Gemini extractor.
`extractGeminiRoot` at lines 342–364 reads generation fields, not Decisions input and questions.
Lines 53–54 return `ErrNoPromptText` when valid JSON contains no recognized prompt text.
`prompt_service.go:175–177` permits that condition.
`prompt_enqueue.go:44–47` skips the asynchronous snapshot and returns `nil`.
Thus, unchanged extractors silently omit text control coverage. They do not inherently reject Decisions requests.

For text-only strings, a small adapter can reuse existing recursive helpers:

- Moderation: approximately three adapter lines plus a protocol constant can pass `input` and `questions` to `collectSystemOneText`.
- Prompt audit: approximately two switch lines can adapt these fields for `extractSystemOneSegments` at lines 131–167.
- The handler also needs the existing control invocation with the Decisions protocol identifier.

These estimates describe adapter statements, not a completed patch or complete multimodal support.
The recursive text collectors can also collect media URLs and inline encoded data.
For multimodal requests, add a small Decisions content walker that selects actual text fields.
That requires tens of lines and focused coverage, rather than a broad schema validator.
Image moderation requires a separate deliberate implementation.

**Keep:** Separate endpoint files, existing error and response helpers, Decisions usage extraction, and a small adapter for configured text controls.
If the owner cuts text controls, record that explicit feature omission before acceptance.

**Cut:** Legacy Gemini-file edits, shared-executor refactors, generation-response conversion, copied header utilities, and claims of automatic multimodal coverage.

## 5. Normalize once and preserve the existing base URL contract

`backend/internal/service/account.go:1012` delegates `GetMappedModel` to `ResolveMappedModel` at lines 1019–1033.
The latter applies mappings to the requested string.
`normalizeRequestedModelForLookup` at lines 918–929 trims whitespace and handles a custom-tools alias.
It does not remove `models/`.
Thus, `models/gemini-decision-1` and `gemini-decision-1` can select different account mappings and allowlist entries.

`backend/internal/service/channel_service.go:631–646` lowercases names for channel mapping without removing `models/`.
Lines 480–492 apply exact and wildcard mapping.
`ResolveChannelMappingAndRestrict` at lines 618–626 currently returns `restricted=false`.
The comment at lines 615–617 places restrictions in the scheduler.
Do not treat this method as a second authorization barrier.

Dynamic pricing accepts the prefix through `pricing_service.go:1376–1379` lookup candidates.
Billing fallback matching uses its own known-family branches, not that generic prefix-removal mechanism.
An exact Decisions fallback therefore needs a canonical bare model name.

If both public spellings remain accepted, normalize once at the Decisions boundary for internal mapping and pricing.
Retain the original client name for request records.
Apply the public allowlist to the original spelling before internal model rewriting.
Write the resolved model into the native body only when required.
Do not change shared normalization rules for unrelated endpoints.

`Account.GetGeminiBaseURL` at `account.go:1127–1135` trims whitespace and supplies the default for an empty base.
Only Antigravity API-key handling appends `/antigravity` automatically.
For Gemini, the method retains a configured `/v1beta` path.
`validateUpstreamBaseURL` delegates to the URL policy.
`backend/internal/util/urlvalidator/validator.go:67–69` and line 101 trim trailing slashes, not a trailing `/v1beta` segment.

The generation builder at `backend/internal/service/gemini_upstream_url.go:23–44` adds `/v1beta/models/...`.
The model-list builder at `gemini_models_endpoints.go:235–240` also adds `/v1beta/models`.
Neither is a Decisions root-operation builder.

The smallest Decisions builder preserves the current root-base contract:

```text
https://relay.example/prefix/ -> https://relay.example/prefix/v1beta/decisions
https://relay.example/v1beta -> https://relay.example/v1beta/v1beta/decisions
```

Trim a final slash and append the fixed Decisions path.
A pasted version suffix does not already work under the existing contract.
If support for both base forms is required, remove one terminal `/v1beta` from the parsed URL path once.
Preserve any relay prefix. Do not probe alternate paths after a failed request.

**Keep:** One endpoint-local model normalization rule and one fixed URL builder with the existing URL policy.
Support a version-suffixed base only when that convenience is part of acceptance.

**Cut:** Global normalization changes, model aliases without a requirement, alternate-path retries, and relay-specific URL guesses.

## Handoff

No implementation or tests ran in this read-only review.
The minimum change set consists of new Decisions service and handler files, a POST route, and accurate endpoint metadata.
Add the exact price fallback, eligibility exclusions, and small configured-control adapters for correct default operation.
Keep the Composite body fallback if Composite groups remain in scope.
No signature-rectifier target file needs an edit.
