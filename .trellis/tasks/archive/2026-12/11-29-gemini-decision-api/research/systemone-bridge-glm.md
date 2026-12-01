# System One to Gemini Decisions bridge: read-only audit (GLM)

Source: pristine `Wei-Shaw/sub2api` `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58`. `git rev-parse HEAD` returned this value. Paths below are relative to `backend/internal/` of that clone unless they start with `plugins/` or `.trellis/`.
Plugin baseline: `plugins/gemini-decisions/patches/gemini-decisions.patch` (689 lines). Citations use `patch:L<n>`.
This audit is independent. It did not read `research/systemone-bridge-deepseek.md`. It changed no repository file and no plugin.

Evidence tags:
- **V** read in the v0.2.26 source.
- **P** read in the plugin patch.
- **S** stated in `research/google-decisions-api-spec.md`.
- **I** inference. It needs one authenticated probe or the official `CreateDecision` reference before coding.

## 1. Exact v0.2.26 System One schema and validation

### 1.1 Request

Entry: `ValidateSystemOneRequest(body []byte) (string, error)` at `pkg/typesafe/systemone.go:25`. It returns `jev-latest` on success.

| Item | Rule | Error text | Source |
| --- | --- | --- | --- |
| Body | Must parse as JSON. | `invalid JSON request` | `systemone.go:27-29` |
| Top-level keys | No duplicate key. Decoded spelling counts, so `\u006dodel` equals `model`. No case variant of `model`, `state`, `questions`, `stream`. `strings.EqualFold` is used, so `ſtate` hits `state`. | `<scope> contains duplicate field %q`. `<scope> field %q must be written as %q`. | `systemone.go:173-202`, tests `:43-53` |
| Unknown top-level fields | Allowed. The native route forwards them. Example: `"extension":[1,null]`. | none | test `systemone_test.go:29` |
| `model` | Required. Must be a JSON string with a non-blank value. Must equal `jev-latest` byte for byte. `" jev-latest "` is rejected. | `model must be a non-empty string`. `model must be jev-latest`. | `systemone.go:37-43`, `:144-150` |
| `state` | Required. First byte is `{` or `[`, or the value is a valid JSON string. `""` is valid. `null`, numbers, and booleans are rejected. | `state is required`. `state must be a string, object, or array`. | `systemone.go:44-46`, `:152-166` |
| `questions` | Required. First byte is `{`. It decodes to a non-empty object. Keys are question IDs with no charset or length rule. Duplicate IDs are rejected. | `questions must be a non-empty object`. | `systemone.go:47-54` |
| `stream` | Optional. Absent or `null` passes. Any other value must be a JSON boolean. `true` is rejected with `ErrStreamingUnsupported`. `false` passes. | `stream must be a boolean`. `typesafe system one does not support streaming`. | `systemone.go:11`, `:55-63` |
| Each question | First byte is `{`. Keys `type`, `instructions`, `criteria` get the duplicate and case check. | `question %q must be an object`. | `systemone.go:72-84` |
| `type` | Required non-blank string. Exact `noul`, `choice`, or `score`. No trim. | `question %q: question type must be a non-empty string`. `question %q: unsupported type %q`. | `systemone.go:85-88`, `:130-132` |
| `instructions` | Optional and nullable for all three types. Any other value is a string, object, or array. The check is shallow: first byte or valid string. | `question %q: instructions is required`. `question %q: instructions must be a string, object, or array`. | `systemone.go:89-93`, `:136-142` |
| `noul` `criteria` | Optional and nullable. Any other value starts with `{` and decodes as an object. Only the keys `true` and `false` get the description check. Other keys are not checked. Test: `"extension":42` passes. | `question %q: noul criteria must be an object`. `question %q: noul criteria true ...`. | `systemone.go:96-109`, test `:20` |
| `choice` `criteria` | Required object. Missing, `null`, and `[]` are rejected. `{}` passes. Each value is an optional description: string, object, array, or `null`. | `question %q: choice criteria must be an object`. `question %q: choice criteria value ...`. | `systemone.go:110-119`, tests `:21-22`, `:47-51` |
| `score` `criteria` | Required array with at least one element. An object is rejected. Each element is a string, object, or array. `null` and number elements are rejected. | `question %q: score criteria must contain at least one level`. `question %q: score criteria value ...`. | `systemone.go:120-129`, tests `:23-26`, `:52-55` |
| Unknown question fields | Allowed. The native route forwards them. | none | test `:29` |

Checks run in this order: JSON parse, top-level keys, `model`, `state`, `questions`, `stream`, then each question. The question loop uses Go map iteration (`systemone.go:64-68`), so the first reported question error is not deterministic.

Object and array checks read the first byte only. The content of `{}` and `[]` values is not inspected, except the `noul` `true`/`false` values and the `choice` values.

### 1.2 Response decode and relay

`DecodeSystemOneResponse(r io.Reader)` at `pkg/typesafe/client.go:69`:

- It reads at most 4 MiB plus one byte. A longer body returns `ErrSystemOneResponseTooLarge` (`client.go:65-77`).
- The body must be valid JSON and a JSON object (`client.go:78-84`).
- `model` decodes as a string. A missing or non-string value gives `""` (`client.go:87-88`).
- `usage.input_tokens` and `usage.output_tokens` pass through `systemOneTokenCount` (`client.go:104-129`). It accepts integers, floats, and numeric strings. It rounds. A value of zero or less gives 0. It caps the value at 2^40.

`ForwardSystemOne` at `service/gateway_systemone.go:34` sends the body byte-exact and returns the upstream body byte-exact (`:99-112`). It fills `ForwardResult.Usage{InputTokens, OutputTokens}`, `Model = jev-latest`, `UpstreamModel` = account mapping or `""`, and `UpstreamResponseModel = decoded.Model`.
The handler writes the body with `c.Data(result.StatusCode, result.ContentType, result.Body)` (`handler/gateway_systemone.go:246`). The media type is the upstream JSON type. A non-JSON type becomes `application/json` (`service/gateway_systemone.go:185-194`).

Answer shapes that v0.2.26 shows:

| Type | Shape | Source |
| --- | --- | --- |
| `noul` | `{"type":"noul","noul":<number 0..1>}` | `client.go:156-170`, `client_test.go:22` |
| `choice` | `{"type":"choice","choice":"a"}` | `service/gateway_systemone_test.go:75` |
| `score` | Not present in the repository. | — |

The response `model` is the concrete model that served the request, for example `jev-1.13.0` (`service/gateway_systemone_test.go:75`, `:99`).

The in-repo client `Evaluate` (`client.go:132-173`) is the strictest known System One consumer. It rejects a 2xx body with a blank `model`. It rejects any requested `noul` question whose answer lacks `noul` in `[0,1]`. A bridged response must keep `model` and a per-question `noul` to stay compatible with it. **I** The official SDK parser was not read.

### 1.3 Native error envelope

The native route writes Anthropic-style errors with `h.errorResponse` (`handler/gateway_handler.go:2161-2174`): `{"type":"error","error":{"type":T,"message":M}}`.

| Condition | Status | `T` | Message | Source |
| --- | --- | --- | --- | --- |
| No API key or group | 401 | `authentication_error` | `Invalid API key` | `gateway_systemone.go:43` |
| No user subject | 500 | `api_error` | `User context not found` | `:48` |
| Body read timeout | 408 | `invalid_request_error` | from `requestBodyReadFailure` | `:59-64`, `handler/request_body_read_log.go:17-23` |
| Body over memory budget | 503 with `Retry-After: 1` | OpenAI format from `groupModelAllowlistErrorWriter`, so `code` is `model_not_found` | `Request body buffering capacity is exhausted; retry later` | `:59-60`, `server/middleware/request_body_memory.go:30-38` |
| Validation | 400 | `invalid_request_error` | `err.Error()` from section 1.1 | `:66-70` |
| Group is not TypeSafe | 404 | `not_found_error` | `System One is only available for TypeSafe and compatible Composite groups` | `:72-76` |
| No account before any failover | from classifier | from classifier | from classifier | `:139-146` |
| No account after failover | from `handleFailoverExhausted` | `upstream_error` and others | `mapUpstreamError` | `:148-162`, `gateway_handler.go:2010-2025` |
| Upstream 400, 413, 422 | same status | `upstream_error` | `TypeSafe rejected the request` | `:228-236` |
| Other terminal upstream status | 502 | `upstream_error` | `TypeSafe rejected the request` | `:230-234` |
| Response over 4 MiB | 502 | `upstream_error` | `TypeSafe response exceeds the gateway size limit` | `:238-241` |
| Other forward error | 502 | `upstream_error` | `TypeSafe upstream request failed` | `:242` |

The native route never sends upstream error text to the client. `SystemOneUpstreamError` carries only `StatusCode` (`service/gateway_systemone.go:24-26`). `client.go:150` states the reason: provider bodies can echo user input or credentials.

## 2. Field-by-field translation matrix

### 2.1 Request: System One to Gemini Decisions

The lowest-bloat request translation is a rename. It keeps `questions` opaque.

| System One | Gemini Decisions | Rule | Tag |
| --- | --- | --- | --- |
| `model: "jev-latest"` | `model: "gemini-decision-1"` | Rewrite. Google does not serve `jev-latest`. | S |
| `model: "gemini-decision-1"` | same | Copy. | S |
| `model: "models/gemini-decision-1"` | `model: "gemini-decision-1"` | Remove the prefix once at the boundary. The handler of `/v1beta/decisions` does the same (`patch:L75`). | P |
| Any other `model` | — | Reject locally with 400. See decision D3. | — |
| `model` after account `model_mapping` | upstream `model` | `ForwardDecisions` applies `account.GetMappedModel(model)` on the bare name and calls `RewriteModel` only when the value changes (`patch:L564-571`). No bridge code. | P |
| `state` string | `input` string | Rename. | S |
| `state` object or array | `input` object or array | Pass through verbatim. The TypeSafe object schema is not in v0.2.26. Google validates. | I |
| `questions` | `questions` | Pass through verbatim as one JSON value. Decisions limits: 1–1,000 questions, keys `[A-Za-z0-9_-]+` of 1–64 characters. System One has no key rule. | S, V |
| `questions.<id>.type` | same | Same three values. | V, S |
| `questions.<id>.instructions` | same | Both accept string, content object, or array. System One also accepts `null` or absent. Pass through. | V, S |
| `noul.criteria` `{true:…, false:…}` | `criteria` | Decisions shape is not in the spec file (`"criteria": {}`). One plugin fixture shows a two-element array (`tests/test_gemini_decisions_prompt_audit_test.go:24`). A map-to-array rule is possible. | I |
| `choice.criteria` `{key: description or null}` | `criteria` | One plugin fixture uses the same map shape (`...prompt_audit_test.go:23`). Decisions needs 2–255 options. System One accepts `{}`. | I, S, V |
| `score.criteria` `[level, …]` | `criteria` | Decisions rubric shape is unknown. Decisions needs 2–255 levels. System One accepts one level. | I, S, V |
| `stream: false` or `null` | — | Drop. | V |
| `stream: true` | — | Reject before bridging with the native 400 text. | V |
| Unknown top-level fields | — | Drop. They are not representable. | V |
| Unknown question fields | forwarded | They stay inside the opaque `questions` value. Google decides. | V |
| Duplicate keys and case variants | — | `rejectConflictingFields` returns OpenAI 400 before the handler (`middleware/request_field_conflict.go:60-68`, `:91-93`). The native validator rejects them also. | V |

Unrepresentable input: `stream`, unknown top-level fields, and question IDs outside the Decisions charset.

### 2.2 Response: Gemini Decisions to System One

The spec file shows only `type` and `confidence` in an answer (`google-decisions-api-spec.md:40-45`). The result field names for each type are not in any local source. Rows marked **I** need a probe.

| Gemini Decisions | System One | Rule | Tag |
| --- | --- | --- | --- |
| `answers.<id>.type` | `answers.<id>.type` | Copy. | S, V |
| `answers.<id>` result for `noul` | `answers.<id>.noul` | A number in `[0,1]` equal to the probability that the described condition holds. The source field is unknown. | I |
| `answers.<id>` result for `choice` | `answers.<id>.choice` | The selected option key. One plugin fixture has `{"answers":{"q":{"choice":"a"}}}` (`tests/test_gemini_decisions_service_test.go:118`). | I |
| `answers.<id>` result for `score` | `answers.<id>.score` | The v0.2.26 repository has no score answer. The Decisions level shape is unknown. | I |
| `confidence` | `confidence` | Copy as an extra field. | S |
| `legend` | `legend` | Copy as an extra field. | I |
| `probabilities` | `probabilities` | Copy as an extra field, or use it as the `noul` source. | I |
| `prompt_feedback` | `prompt_feedback` | Copy at top level. Emit `answers: {}` when `answers` is absent. Record usage. | S, I |
| top-level `model` (absent upstream) | `model` | Synthesize from `result.UpstreamModel`. | S, P |
| `usage.total_input_tokens` | `usage.input_tokens` | Copy. It equals `InputTokens + CacheReadInputTokens` from `ParseUsage` (`patch:L316-334`). | S, P |
| `usage.total_output_tokens + total_thought_tokens` | `usage.output_tokens` | Sum. `ParseUsage` uses the same sum for `OutputTokens`. | S, P |
| `usage.initial_input_tokens`, `input_tokens_by_modality`, `total_cached_tokens`, `total_tokens` | — | Drop. System One has no field for them. | S |
| Unknown answer fields | kept | Copy each answer object after the field mapping. | — |

### 2.3 Error envelope

| Condition | `/v1beta/decisions` today | Bridge on `/v1/systemone` |
| --- | --- | --- |
| Bad JSON, bad model, bad structure | Google 400 (`patch:L74-79`) | Anthropic 400 `invalid_request_error`, same text as native (`gateway_systemone.go:66-70`) |
| Wrong group | Google 400 (`patch:L81-85`) | Anthropic 404 `not_found_error`, native text (`gateway_systemone.go:74`) |
| Moderation block | `googleSecurityAuditError` (`patch:L87-89`) | `h.anthropicSecurityAuditError` (`security_audit_errors.go:64-79`) |
| Billing, concurrency, no account | `googleErrorWithType`, `googleConcurrencyError` | `h.errorResponse`, `h.handleConcurrencyError(..., false)` |
| Upstream 400, 413, 422 | Google body byte-exact (`patch:L223-227`) | Anthropic envelope, same status, `upstream_error`, fixed message (`gateway_systemone.go:228-236`) |
| Other terminal upstream status | Google body byte-exact | Anthropic 502 `upstream_error` |
| Failover exhausted | `handleGeminiFailoverExhausted`, Google format (`patch:L160`, `:216`) | `h.handleFailoverExhausted(c, err, service.PlatformGemini, false)` (`gateway_handler.go:1961-2001`). It applies the Gemini passthrough rules and writes Anthropic format. |
| Transport error, unreadable 2xx | Google 502 (`patch:L228`) | Anthropic 502 `upstream_error` |

Middleware errors on `/v1/systemone` keep their current mixed formats. The bridge does not add to them. `apiKeyAuth` writes Anthropic format. `groupModelAllowlist` writes OpenAI 404 (`middleware/group_model_allowlist.go:146-159`). `rejectConflictingFields` writes OpenAI 400 (`request_field_conflict.go:77-95`). `compositeTarget` and `requireGroupAnthropic` write Anthropic format (`middleware/middleware.go:105-117`, `:143-160`).

## 3. Routing and trigger analysis on `POST /v1/systemone`

### 3.1 Middleware chain today

`server/routes/gateway.go:199-220` registers the route as `gateway.POST("/systemone", h.Gateway.SystemOne)` at `:220`. The chain runs in this order:

1. `groupBodyLimit` (`:42-48`, `:200`). `/v1/systemone` is in `textBodyRoutes` (`:37`), so the limit is `cfg.Gateway.TextMaxBodySize`. The default is 32 MiB (`config/config.go:2635`). `/v1beta/decisions` uses `MaxBodySize`, default 256 MiB (`config.go:2629`, `gateway.go:359`).
2. `clientRequestID`, `opsErrorLogger`, `endpointNorm` (`:201-203`). `endpointNorm` sets inbound endpoint `/v1/systemone` (`handler/endpoint.go:100-101`, `:282-294`).
3. `apiKeyAuth` (`:204`). The task text names `APIKeyAuthWithSubscription`. The source uses `gin.HandlerFunc(apiKeyAuth)`, type `middleware.APIKeyAuthMiddleware` (`server/middleware/wire.go:18`, `:25`). `APIKeyAuthWithSubscriptionGoogle` is on `/v1beta` (`gateway.go:363`) and `/antigravity/v1beta` (`:538`). It is not on `/v1`.
4. `groupModelAllowlist` (`:206`). It reads body candidates and checks each one (`middleware/group_model_allowlist.go:31-89`). `models/` is stripped as a candidate (`service/group_model_allowlist.go:156-157`). A Gemini group with an enabled allowlist must list `jev-latest` and `gemini-decision-1` for bridged traffic. A rejection is an OpenAI 404.
5. `rejectConflictingFields` (`:207`). Duplicate members get an OpenAI 400.
6. `compositeTarget` (`:208`, `:572-627`). It acts on Composite groups only. It reads the body model with `FromBodyForRoute` (`:599`). It resolves with endpoint `compositeRouteEndpointForPath("/v1/systemone")`, which is `any` (`:689-711`). On a match it stores the target platform, the upstream model, and the public model in the context (`service/composite_platform.go:37-52`). It rewrites the body `model` when the upstream model differs (`gateway.go:617-621`).
7. `requireGroupAnthropic` (`:209`, `middleware.go:143-160`).
8. `h.Gateway.SystemOne` (`handler/gateway_systemone.go:39`).

The handler then runs `ValidateSystemOneRequest` (`:66`), `ensureCompositeTargetPlatform` (`:71`), and the platform gate (`:72-76`).

Resolver order (`service/composite_route_resolver.go:97-180`): explicit route, then account model ownership, then `DetectModelPlatform`. `DetectModelPlatform` maps `jev-latest` and `jev-*` to TypeSafe (`service/composite_platform.go:203-204`) and `gemini-*` to Gemini (`:183-185`). It removes `models/` first (`:138`).
`matchCompositeRoute` skips a route whose endpoint differs from the request endpoint and is not `any` (`composite_route_resolver.go:196-198`). The request endpoint is `any`, so only routes with endpoint `any` match `/v1/systemone`.

### 3.2 Outcome today

| Group | `model` | Result today | Source |
| --- | --- | --- | --- |
| Gemini | `jev-latest` | 404 `not_found_error` `System One is only available for TypeSafe and compatible Composite groups`. No scheduling. | `gateway_systemone.go:72-76` |
| Gemini | `gemini-decision-1`, `models/gemini-decision-1`, custom name | 400 `invalid_request_error` `model must be jev-latest`. The model check runs before the platform gate. | `pkg/typesafe/systemone.go:41-43`, `gateway_systemone.go:66-70` |
| Composite, route `jev-latest` to Gemini with endpoint `any` | `jev-latest` | 404. The middleware resolves Gemini. The gate requires TypeSafe. | `gateway.go:615-616`, `gateway_systemone.go:72-76` |
| Composite, no route | `jev-latest` | Detector gives TypeSafe. Native path. The result depends on TypeSafe accounts. | `composite_platform.go:203-204` |
| Composite | `gemini-decision-1` | Detector gives Gemini. Native validator rejects with 400 `model must be jev-latest`. | `composite_route_resolver.go:167-177`, `systemone.go:41-43` |
| Composite | custom name with no route | Not resolved. Native path. 400 for a non-`jev-latest` name. | `composite_route_resolver.go:178-179` |
| TypeSafe | `gemini-decision-1` | 400 `model must be jev-latest`. Unchanged by the bridge. | `systemone.go:41-43` |

### 3.3 Trigger design

Recommended trigger: dispatch at the route on the already-resolved platform.

```go
systemOneHandler := func(c *gin.Context) {
	if getGroupPlatform(c) == service.PlatformGemini {
		h.Gateway.SystemOneDecisions(c)
		return
	}
	h.Gateway.SystemOne(c)
}
```

`getGroupPlatform` (`gateway.go:559-570`) returns the resolved target for a Composite group. It returns the group platform otherwise. It reads the context only. It does not read the body.

Result per case:

| Group | `model` | Target |
| --- | --- | --- |
| Gemini | any | `SystemOneDecisions`. It admits `jev-latest`, `gemini-decision-1`, and `models/gemini-decision-1`. |
| Composite, detector or `any` route gives Gemini | `gemini-decision-1`, or `jev-latest` with an `any` route to Gemini, or a custom name with an `any` route to Gemini | `SystemOneDecisions` |
| Composite, resolved to another platform | `jev-latest` | native `SystemOne` |
| Composite, unresolved | custom name | native `SystemOne`, then 400 |
| TypeSafe | any | native `SystemOne` |

The bridge canonicalizes the model to `gemini-decision-1` before selection, channel mapping, forwarding, and usage.

Account selection on a Gemini group uses mixed scheduling (`service/gateway_scheduling.go:80-86`, `:1041-1046`) and prefers OAuth accounts (`:2179`, `:2296-2298`). `GeminiDecisionsExclusions` and the post-selection `IsGeminiDecisionsAccount` check already remove those accounts (`patch:L133`, `:192-198`).
A Gemini account with no `model_mapping` supports every model (`service/account.go:993-1002`). A Gemini account with a mapping must contain the key `gemini-decision-1` to serve bridged traffic (`account.go:1003-1007`).

### 3.4 Native TypeSafe routing stays untouched

- `handler/gateway_systemone.go` gets no edit. `service/gateway_systemone.go` and `pkg/typesafe/client.go` get no edit.
- `typesafe.ValidateSystemOneRequest` runs unchanged for the native path. The bridge calls the same function for the structure check (section 5).
- `ForwardSystemOne` requires `account.IsTypeSafe()` and `AccountTypeAPIKey` (`service/gateway_systemone.go:36`). A Gemini account never enters it.
- TypeSafe groups never reach the dispatch branch. `getGroupPlatform` returns `typesafe`.
- The existing upstream tests are the regression guard: `pkg/typesafe/systemone_test.go`, `handler/gateway_systemone_test.go`, `service/gateway_systemone_test.go`.

## 4. Billing, endpoint metadata, and controls

### 4.1 Endpoints

| Field | Value | Source |
| --- | --- | --- |
| `InboundEndpoint` | `/v1/systemone` | `endpoint.go:100-101`, `handler/gateway_systemone.go:255` |
| `UpstreamEndpoint` today for `PlatformGemini` | `/v1beta/models`. `DeriveUpstreamEndpoint` returns `EndpointGeminiModels` for every inbound endpoint except `cachedContents`. | `endpoint.go:236-240` |
| `UpstreamEndpoint` with the plugin patch | `/v1beta/models`. The patch adds a branch for inbound `/v1beta/decisions` only (`patch:L15-24`). | P |
| `UpstreamEndpoint` required | `/v1beta/decisions`. Add one branch: `inbound == EndpointSystemOne` returns `EndpointGeminiV1BetaDecisions` under `PlatformGemini`. | — |

### 4.2 Quota platform

`QuotaPlatform` (`service/gateway_usage_billing.go:116-130`) reads `ForcePlatform`, then the resolved target, then the group platform. A Composite group gives `""` at the last step.
Bridged requests on a Gemini group consume the `gemini` user platform quota. Bridged requests on a Composite group resolved to Gemini consume the same quota.

### 4.3 Billing model

`recordUsageBillingModel` (`gateway_usage_billing.go:927-946`):

1. `concreteBillingModel = result.Model` when it is not blank. `ForwardDecisions` sets `Model` to the `model` argument (`patch:L636`).
2. A channel with `billing_model_source = channel_mapped` replaces it with `ChannelMappedModel`.
3. A channel with `billing_model_source = requested` replaces it with `OriginalModel`.
4. A Composite group runs `compositeBillableModel`. It keeps the replaced name only when an explicit channel price exists for it (`:1108-1117`).
5. `billableModelWithFallback` falls back to `UpstreamModel`, then `Model`, when the name has no price (`:1122-1137`).

Without a channel, `BillingModelSource` is empty (`service/channel_service.go:618-620`). The billing model is then `result.Model`.

| Client model on a Gemini group | `result.Model` | Price source | Price | Tag |
| --- | --- | --- | --- | --- |
| `jev-latest` | `gemini-decision-1` | fallback, exact match (`patch:L445-448`, `:457-459`) | $0.10 per 1M input and per 1M cache-read. Output $0. | P |
| `gemini-decision-1` | `gemini-decision-1` | same | same | P |
| `models/gemini-decision-1` without a strip | `models/gemini-decision-1` | no match. `getFallbackPricing` has no generic Gemini branch (`billing_service.go:1228-1251`, returns `nil` at `:1473`). `calculateTokenCost` logs `Calculate cost failed` and returns cost 0 (`gateway_usage_billing.go:1318-1320`). | **$0** | V |
| `jev-latest` with channel source `requested` | `jev-latest` | fallback card `billing_service.go:797-801`, `:1167-1169` | $0.042 per 1M input. Cache-read price is not set, so cached tokens cost $0. | V |
| any | any | group or channel price (`resolveChannelPricing`, `gateway_usage_billing.go:1172-1182`, `:1300-1304`) | admin value | V |

Token classes for cost: `Usage.InputTokens = max(total_input − total_cached, 0)`, `CacheReadInputTokens = total_cached`, `OutputTokens = total_output + total_thought` (`patch:L316-334`, `:639-641`). Cost is `(InputTokens + CacheReadInputTokens) × price × multiplier` at the fallback price. Group and user-group multipliers and the peak factor apply as for any token request (`gateway_usage_billing.go:905-924`).

Other paths:
- `applyAccountStatsCost` uses `result.UpstreamModel` and `result.Model` (`gateway_usage_billing.go:850-860`). Both are `gemini-decision-1`.
- The inflight estimate uses `tokenInflightEstimate(model, body)` (`handler/gateway_inflight_reservation.go:27-34`). With `model = gemini-decision-1` the fallback price applies and the reservation works.
- `upstreamPriceFactor` is 1 for a `ForwardDecisions` result. It does not apply (`gateway_usage_billing.go:1013-1018`).
- `UpstreamResponseModel` is empty. The response-model billing path does not run (`gateway_usage_billing.go:818-834`).

The `jev-latest` fallback price of $0.042 never applies to a bridged request unless an admin sets channel source `requested`.

### 4.4 Content moderation and prompt audit

Both controls read the protocol string:
- Keyword moderation: `service/content_moderation.go:937`.
- API moderation: `service/content_moderation.go:980`.
- Async prompt audit: `securityaudit/prompt_enqueue.go:44`.
- Blocking prompt audit: `securityaudit/prompt_service.go:175`.

The bridge passes the original System One body with protocol `typesafe_systemone`. This needs no change to `content_moderation_input.go` or `prompt_snapshot.go`. The `typesafe_systemone` extractors already cover question IDs, every question field except `type`, unknown top-level fields, and `state` (`service/content_moderation_input.go:49-52`, `:72-107`. `securityaudit/prompt_snapshot.go:109-110`, `:131-168`).
The `gemini_decisions` cases of the patch stay for `/v1beta/decisions` only (`patch:L400-401`, `:485-489`).
The audit runs once, before the scheduling loop. `runSecurityAudit` caches a pass for the request (`handler/security_audit_helper.go:72-77`). The bridge must not run a second audit on the translated body.
The audit input gets `Provider = gemini`, `Model` = client model, `Endpoint = /v1/systemone` (`handler/content_moderation_helper.go:83-117`).

## 5. Minimal anti-bloat architecture and overlap audit

### 5.1 Reuse without new loops

| Symbol | Reuse | Change |
| --- | --- | --- |
| `ForwardDecisions` (`patch:L558-689`) | The bridge passes the translated Decisions body. Per-account model rewrite, error policy, usage parse, and ops events stay inside it. | none |
| `IsGeminiDecisionsAccount` (`patch:L533-535`) | Same predicate in the shared loop. | none |
| `GeminiDecisionsExclusions` (`patch:L538-555`) | Same exclusions in the shared loop. | none |
| `geminidecisions.ParseUsage`, `RewriteModel`, `ExtractModel` | Same package for the two translation functions. | add 3 small pure functions |
| Handler loop (`patch:L105-270`) | Extract into one method with protocol hooks. Both entry points call it. | refactor |

Shared loop: `serveDecisions(c, apiKey, subject, reqLog, req, proto)`.

`req` carries `model`, `effectiveModel`, `bodyModel`, and the Decisions `body`.

`proto` has six functions:

| Hook | `/v1beta/decisions` | `/v1/systemone` bridge |
| --- | --- | --- |
| `writeError(status, errType, message)` | `googleErrorWithType`. Pass `googleClientErrorType(status)` at the four current `googleError` sites to keep the ops error type. | `h.errorResponse` |
| `concurrencyError(err, slot)` | `googleConcurrencyError` | `h.handleConcurrencyError(c, err, slot, false)` |
| `failoverExhausted(err)` | `h.handleGeminiFailoverExhausted` | `h.handleFailoverExhausted(c, err, service.PlatformGemini, false)` |
| `upstreamError(err)` | `c.Data(status, "application/json", body)` | `h.errorResponse` with the native 400/413/422 rule |
| `respond(result)` | `c.Data(status, "application/json", body)` | translate, then `c.Data(status, "application/json", systemOneBody)` |
| `respond` after usage | usage task with `clientRequestedUsageFields` | same. The fallback model is the client spelling, so `RequestedModel` keeps `jev-latest`. |

Admission stays in each entry point. The loop has no audit call today (`patch:L86-89` is before the loop), so the bridge audit runs before the loop.

New pure functions in `pkg/geminidecisions`:

| Function | Input | Output |
| --- | --- | --- |
| `DecisionsModel(bodyModel string) (string, bool)` | client model | `gemini-decision-1` and `true` for `jev-latest`, `gemini-decision-1`, `models/gemini-decision-1`. |
| `SystemOneToDecisions(body []byte, model string) ([]byte, error)` | System One body | `{"model":…,"input":<state>,"questions":<questions>}` built from `map[string]json.RawMessage`. It copies `state` and `questions` as raw values and keeps exact numbers. |
| `DecisionsToSystemOne(body []byte, model string) ([]byte, error)` | Decisions 2xx body | System One body per section 2.2. It needs the result-field names from decision D1. |

### 5.2 Structure check without a native edit

`ValidateSystemOneRequest` couples the structure check to `model == jev-latest` (`pkg/typesafe/systemone.go:41-43`). Its helpers are not exported.
Recommended zero-edit method: the bridge admits the model first, then calls `sjson.SetBytes(body, "model", typesafe.JevLatestModel)` on a copy and passes the copy to `ValidateSystemOneRequest`. The validator still rejects duplicate keys and case variants. The translation reads the original body.
Alternative: add an exported `ValidateSystemOneRequestForModel(body, allowed func(string) bool)` in `systemone.go` and make the native function call it. This edits a native file with no behavior change. See decision D7.

### 5.3 Files to add or edit in `gemini-decisions.patch`

| File | Kind | Change | Other-plugin owner |
| --- | --- | --- | --- |
| `backend/internal/server/routes/gateway.go` | edit, new hunk at `:220` | Replace `h.Gateway.SystemOne` with `systemOneHandler` from section 3.3. | none |
| `backend/internal/handler/gemini_decisions_handler.go` | plugin file | Extract `serveDecisions`. Add `SystemOneDecisions`. Add `googleDecisionsProtocol` and `systemOneDecisionsProtocol`. | none |
| `backend/internal/pkg/geminidecisions/decisions.go` | plugin file | Add the three functions from 5.1. | none |
| `backend/internal/handler/endpoint.go` | edit, same hunk as `patch:L15-24` | Add `if inbound == EndpointSystemOne { return EndpointGeminiV1BetaDecisions }`. | none |
| `backend/internal/service/gemini_decisions_service.go` | plugin file | none | none |
| `backend/internal/service/billing_service.go` | already edited by the patch | none. Both fallback cards exist. | none |
| `backend/internal/service/content_moderation_input.go`, `securityaudit/prompt_snapshot.go` | already edited by the patch | none | none |
| `backend/internal/handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*` | native | none | none |
| `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go` | test | translation cases | — |
| `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go` | test | bridge admission, error envelope, usage, model canonicalization | — |
| `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go` | test | dispatch, endpoint metadata | — |

No change to `wire.go`, `wire_gen.go`, the database, or the frontend.

### 5.4 Overlap count

File sets of the other plugins come from `diff --git` headers in their patches.

| Plugin | Files touched | Shared with the bridge file set | Count |
| --- | --- | --- | --- |
| `codex-candy-eval` (7 patches) | `internal/codexeval/**`, `handler/admin/account_codex_eval_handler.go`, `handler/admin/codex_inspection_handler.go`, `repository/http_upstream.go`, `repository/account_codex_inspection.go`, `service/account_codex_eval_service.go`, `service/http_upstream_port.go`, `service/codex_inspection_*.go`, `service/admin_account.go`, `web/embed_on.go`, `cmd/server/main.go`, `server/router.go`, `server/routes/admin.go`, frontend | none | 0 |
| `gemini-signature-rectifier` (1 patch) | `handler/admin/setting_handler_runtime.go`, `handler/dto/settings.go`, `service/gemini_messages_compat_service.go`, `service/gemini_native_signature_cleaner.go`, `service/setting_features.go`, `service/settings_view.go`, frontend | none | 0 |
| `sub2api-quota-extension` (1 patch) | `cmd/server/wire_gen.go`, `go.mod`, `go.sum`, `handler/admin/account_quota_script_handler.go`, `repository/account_repo*.go`, `repository/scheduler_cache.go`, `server/routes/admin.go`, `service/account.go`, `service/account_*.go`, `service/admin_account.go`, `service/upstream_billing_probe.go`, `service/wire.go`, frontend | none | 0 |

Total overlap: **0**. The bridge edits no file owned by another plugin. `server/routes/gateway.go` and `handler/endpoint.go` have hunks from this plugin only.
`git apply --binary` applies each patch in lexical order (`plugins/gemini-decisions/scripts/build.py:74-80`). Hunk contexts of `gateway.go` at `:220`, `:366`, and `:634` do not overlap each other.

## 6. Open product decisions

Sign-off is needed before the PRD, the design, or code changes.

- **D1. Decisions answer fields.** No local source gives the result field names for `noul`, `choice`, and `score`, or the shape of `legend` and `probabilities`. Options: (a) run one authenticated probe against `gemini-decision-1` with one question of each type and pin the fields. (b) read the official `CreateDecision` response reference. Recommend (a) plus (b). The request translation does not depend on this. The response translation does.
- **D2. Criteria shapes.** The spec file shows `"criteria": {}` only. `noul` `{true,false}` versus a two-element array, and the `score` rubric shape, are unknown. Options: (a) pass `questions` verbatim and let Google return 400. (b) add local shape rules after the probe. Recommend (a) first, then (b) only for a rule that the probe shows is wrong by construction.
- **D3. Model admission on the bridge.** Options: (a) admit only `jev-latest`, `gemini-decision-1`, and `models/gemini-decision-1`. (b) admit any model and let Google reject. Recommend (a). It fails fast with a 400 and does not spend account state or an upstream call.
- **D4. Price of a bridged `jev-latest` request.** The design bills `gemini-decision-1` at $0.10 per 1M. The `jev-latest` card is $0.042 per 1M with a zero cache-read price. The upstream cost is Google's. Options: (a) keep $0.10. (b) bill `jev-latest`. (c) add a group price on `gemini-decision-1` for bridge traffic. Recommend (a), with (c) for an operator who wants another price.
- **D5. Upstream error text.** The native route sends a fixed message and no upstream text. The `/v1beta/decisions` route sends the Google body byte-exact. Options: (a) fixed message in the System One envelope, with the sanitized upstream message in ops only. (b) pass the Google `message` through inside the Anthropic envelope. Recommend (a). It matches the native contract and the privacy rule at `client.go:150`.
- **D6. `prompt_feedback`.** Options: (a) pass it through at top level and record usage. (b) convert a blocked input to a 4xx error. Recommend (a). It is lossless and the tokens were consumed.
- **D7. Validator access.** Options: (a) the zero-edit `sjson` method from 5.2. (b) an exported `ValidateSystemOneRequestForModel` in a native file. Recommend (a). It leaves `pkg/typesafe` byte-identical.
- **D8. Composite groups.** `/v1/systemone` resolves with endpoint `any`. A `jev-latest` request bridges only through an explicit route with endpoint `any` to Gemini. Options: (a) accept this and document it. (b) add a `systemone` route endpoint kind, which needs an admin UI change. Recommend (a).
- **D9. Response `model` and `output_tokens`.** Options for `model`: (a) `result.UpstreamModel`. (b) the client spelling. Recommend (a). It matches the native rule that reports the model that served the request. For `output_tokens`, recommend `total_output_tokens + total_thought_tokens`, the same sum that `ParseUsage` bills.
- **D10. Local rule for Decisions limits.** System One accepts one score level, an empty `choice` map, and any question ID. Decisions needs 2–255 levels, 2–255 options, and `[A-Za-z0-9_-]{1,64}` IDs. Options: (a) let Google return 400. A 400 never changes account state (`patch:L669-676`). (b) reject locally. Recommend (a) to keep one validator, with a note in the spec.
- **D11. Opt-in.** The trigger is the group platform. Every Gemini group gets the bridge in place of the current 404. Options: (a) no new switch. The group model allowlist is the per-group control. (b) a group setting, which needs a database column and a frontend change. Recommend (a).
- **D12. Discovery.** `/v1/models` on a Gemini group does not list `jev-latest` or `gemini-decision-1`. The current spec excludes `ListModels` changes (`spec/backend/gemini-decisions.md:18`). Recommend to keep that exclusion and document the model names.
