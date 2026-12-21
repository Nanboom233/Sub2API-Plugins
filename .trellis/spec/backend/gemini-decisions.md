# Gemini Decisions API

## 1. Scope / Trigger

Use this contract when you change the native Gemini Decisions route, the System One Gemini bridge, billing, or text controls.
The verified integration baseline is Sub2API v0.2.30.
Owner: [production patch](../../../plugins/gemini-decisions/patches/gemini-decisions.patch).

The plugin adds `POST /v1beta/decisions` for model `gemini-decision-1`.
It also routes `POST /v1/systemone` to Gemini Decisions when the effective group platform is Gemini.
Its handler and service follow the structure of the upstream `POST /v1/systemone` route.
Only Gemini Developer API key accounts serve these routes. This includes AI Studio keys and custom relays.
Native TypeSafe routes, services, and account tests remain unchanged.

These items are out of scope:

- Vertex AI, Gemini OAuth, Code Assist, and Antigravity accounts.
- An `/antigravity/v1beta/decisions` route, an OpenAI `/v1/decisions` route, or reverse Decisions-to-TypeSafe routing.
- Upstream request schema validation for question counts, choice counts, score counts, or question-ID syntax. Google validates these limits.
- Changes to `ListModels`, `GetModel`, database columns, frontend controls, or Wire files.
- Moderation of binary media. Text fields are the only moderated content.

## 2. Signatures

Keep plugin tests out of the production patch.

```go
// backend/internal/pkg/geminidecisions/decisions.go
const GeminiDecisionsModel = "gemini-decision-1"
var ErrDecisionsPromptBlocked = errors.New("Decisions blocked the prompt")

func ExtractModel(body []byte) (string, error)
func RewriteModel(body []byte, model string) ([]byte, error)
func ParseUsage(body []byte) (input, cache, output int, err error)
func ExtractText(root map[string]any) []string
func TranslateSystemOneRequest(body []byte, resolvedModel string) (clientModel, baseModel string, wireBody []byte, questionTypes map[string]string, err error)
func TranslateDecisionsResponse(responseBody []byte, questionTypes map[string]string, responseModel string, inputTokens, outputTokens int) ([]byte, error)

// backend/internal/service/gemini_decisions_service.go
type GeminiDecisionsForwardResult struct {
	ForwardResult
	StatusCode int
	Body       []byte
}

type GeminiDecisionsUpstreamError struct {
	StatusCode int
	Body       []byte
}

func (e *GeminiDecisionsUpstreamError) Error() string

func IsGeminiDecisionsAccount(account *Account) bool
func (s *GatewayService) GeminiDecisionsExclusions(ctx context.Context, groupID *int64) (map[int64]struct{}, error)
func RecordDecisionsResponseError(c *gin.Context, account *Account, statusCode int, requestID, message string)
func (s *GeminiMessagesCompatService) ForwardDecisions(ctx context.Context, c *gin.Context, account *Account, model, bodyModel string, body []byte) (*GeminiDecisionsForwardResult, error)
func WithDecisionsBridgeRestriction(ctx context.Context, requestedModel, effectiveModel string, channelMapping ChannelMappingResult) context.Context
func GeminiDecisionsOwnershipModel(ctx context.Context) string

// backend/internal/handler/gemini_decisions_handler.go
func (h *GatewayHandler) GeminiV1BetaDecisions(c *gin.Context)
func (h *GatewayHandler) SystemOneDecisions(c *gin.Context)

// backend/internal/handler/endpoint.go
EndpointGeminiV1BetaDecisions = "/v1beta/decisions"
```

| Edited upstream file | Change |
| --- | --- |
| `server/routes/gateway.go` | Registers `POST /decisions` on `/v1beta`. Adds a body-model fallback to `compositeGeminiTarget`. Dispatches Gemini `/systemone` requests to `SystemOneDecisions`. |
| `handler/endpoint.go` | Adds the endpoint constant and maps Gemini `/v1beta/decisions` and `/v1/systemone` requests to `/v1beta/decisions`. |
| `service/billing_service.go` | Adds the `gemini-decision-1` fallback price and an exact bare-name lookup branch. |
| `service/content_moderation_input.go` | Adds the `gemini_decisions` protocol case to `extractContentModerationInputCore` for semantic and keyword extraction. |
| `securityaudit/prompt_snapshot.go` | Adds the `gemini_decisions` protocol case. |
| `service/gateway_forward.go` | Adds two context-gated hooks in `checkChannelPricingRestriction` and `isUpstreamModelRestrictedByChannel` for bridged requests. |
| `service/ratelimit_service.go` | Calls `parseGeminiSubsecondRetryResetTime` for official Gemini API-key 429 fallback when `ParseGeminiRateLimitResetTime` returns nil. |
| `server/routes/prompt_audit_route_coverage_test.go` | Registers `/decisions` and adds `gemini_decisions_handler.go` to `/systemone` in the upstream route-coverage manifest. |

## 3. Contracts

### Native route and admission

`POST /v1beta/decisions` inherits the `/v1beta` middleware chain. This includes the body limit, Google API key authentication, and `groupModelAllowlist`.
The allowlist reads the body `model` and treats a leading `models/` as equivalent.
`compositeGeminiTarget` reads the body model only when URL parameters are empty on this route.
It uses `requestmodel.FromBodyForRoute`, removes `models/`, and restores the body with `requestmodel.ResetRequestBody`.

The handler reads the body through `handleRequestBodyReadError`. This keeps native HTTP 408 and memory-budget HTTP 503 responses.
`ExtractModel` requires a JSON object with a nonempty string `model` and returns the body value.
The handler removes a leading `models/` once. Every later step uses this bare model, including usage records.

The handler admits Gemini groups and Composite groups that resolve to Gemini. Other groups receive Google HTTP 400 before scheduling.
Prompt audit and synchronous moderation run before scheduling with protocol `gemini_decisions`.
When risk control excludes accounts, legacy moderation defers until account selection.

### System One bridge routing and translation

On `POST /v1/systemone`, the route wrapper checks `getGroupPlatform(c) == service.PlatformGemini`.
Pure Gemini groups and Composite groups that resolve to Gemini enter `SystemOneDecisions`.
Pure TypeSafe groups and non-Gemini groups stay on `GatewayHandler.SystemOne`.
When no explicit route or platform detection resolves to Gemini, mixed Composite groups that also contain an eligible TypeSafe account or lack an exact Gemini claim stay on `GatewayHandler.SystemOne`.
Ambiguous exact claims from both TypeSafe and Gemini also stay on `GatewayHandler.SystemOne`.
`SystemOneDecisions` rechecks `effectiveAPIKeyPlatform(c, apiKey) == service.PlatformGemini` and returns Anthropic HTTP 404 otherwise.

`TranslateSystemOneRequest` decodes the root object into exact-key `map[string]json.RawMessage`, then decodes nested state, questions, and criteria from raw values.
Upstream `RejectConflictingRequestFields` middleware already rejects nested duplicate and case-conflicting keys before the handler runs.
The translator accepts `jev-latest`, `gemini-decision-1`, `models/gemini-decision-1`, and a Composite `resolvedModel`.
It rejects `stream: true`, `assets`, blank or padded models, and unknown top-level, question, or `noul` criteria keys with HTTP 400.
It drops `stream: false` and `stream: null`.

The translator copies a string `state` verbatim and compacts an object or array `state` with exact JSON numbers.
Every question requires a non-blank string `instructions` field and a `type` of `noul`, `choice`, or `score`.
`noul` criteria accept only `true` and `false`, rename them to `true_description` and `false_description`, keep `""`, and omit `null`.
`choice` criteria require an object, keep `""`, and map `null` descriptions to `""`.
`score` criteria require a non-empty array of non-blank strings.

Prompt audit and synchronous moderation run on the original `clientBody` with protocol `typesafe_systemone` and `anthropicSecurityAuditError`.
When risk control excludes accounts, legacy moderation defers until account selection.

### Eligibility, scheduling, and channel restrictions

Both entry handlers share one scheduling core, `serveDecisions`.
`IsGeminiDecisionsAccount` returns `account != nil && account.Platform == PlatformGemini && account.Type == AccountTypeAPIKey`.
Vertex Express API key accounts use `AccountTypeServiceAccount`. The predicate therefore excludes them without a hostname check.

`GeminiDecisionsExclusions` builds pre-selection exclusions for the effective group.
The handler merges them with failed account IDs through `mergeAccountIDSets`. Exclusions never consume the account switch budget.

Immediately after account selection, `serveDecisions` calls `rejectSelectedAccountIfModerated` with `selectionReleaseFunc(selection)` before slot waits and profit checks.
Native requests pass `googleSecurityAuditError`, and bridged requests pass `anthropicSecurityAuditError`.
On rejection, the helper releases an acquired slot once, writes HTTP 403, and stops the handler before forwarding.
Excluded accounts skip deferred legacy moderation, and the first checked non-excluded account caches its allow decision across failover.

After selection, the handler checks `IsGeminiDecisionsAccount` once. An ineligible account releases its slot and joins the exclusions.

Selection is stateless. The handler passes empty session and metadata keys.
User slots, billing eligibility, inflight reservations via `tokenInflightEstimate(req.baseModel, req.wireBody)`, account waits, and profit admission follow `handler/gateway_systemone.go`.

For both Decisions entry protocols, prepare the native non-stream disconnect tracker before wrapping user and account slot releases. Hold each acquired slot until the attempt or handler ends. Release each slot once.
Selection failure without earlier failover uses `classifyNoAccountErrorFromGin`. Profit-veto exhaustion calls `markOpsRoutingCapacityLimited`.

The handler creates `NewFailoverState(h.maxAccountSwitches, false)` and passes a same-account retry limit of zero.
The handler never selects a failed account again in the same request. Native 503 exclusion resets and pool replay do not apply.

On bridged requests, `GeminiDecisionsOwnershipModel` returns the raw public model of an account-owned Composite route without removing `models/`.
`serveDecisions` passes that raw key to `SelectAccountWithLoadAwareness` so both scheduler modes match exact prefixed or bare account claims.
`serveDecisions` also removes one leading `models/` from the requested billing model and attaches `WithDecisionsBridgeRestriction`.
Two context-gated hooks in `service/gateway_forward.go` select the restricted model for bridged requests across all four billing sources:

| Billing source | Restricted model on bridged requests |
| --- | --- |
| `requested` | Bare requested model (`OriginalModel`) |
| `channel_mapped` | Channel-mapped model if mapped, else bare requested model |
| `response_model` and other sources | Effective pre-account model |
| `upstream` | Per-account forwarded target from `resolveDecisionsUpstreamModel` |

For `requested`, `channel_mapped`, and `response_model`, the restricted model matches native usage billing.
For `upstream`, the restriction checks the forwarded target while native `RecordUsage` still prices the effective pre-account model (`result.Model`).
Non-bridge requests never attach this context and execute the unmodified `gateway_forward.go` code path.

### Forwarding

`ForwardDecisions` sends one request per selected account. It has no same-account retry, backoff timer, or retry event.
It requires a nonempty API key. It does not repeat the eligibility check.

For native `/v1beta/decisions`, the upstream model is `account.GetMappedModel(model)` without a leading `models/`.
When the bridge restriction context is present, `resolveDecisionsUpstreamModel` runs instead.
A direct account mapping on `effectiveModel` wins first.
When no channel mapping changed the model, an account-owned Composite route looks up the raw public key and removes `models/` only from the target.
An explicit channel mapping wins over an account ownership claim unless the account directly maps the channel-mapped model.
The bridge guard first restores `effectiveModel`, and uses `gemini-decision-1` only when `effectiveModel` is empty or `jev-latest`.

`RewriteModel` runs only when `bodyModel` differs from the upstream model. It preserves other fields and exact JSON numbers.
The URL is `strings.TrimRight(validatedBaseURL, "/") + "/v1beta/decisions"`.
The base URL comes from `GetGeminiBaseURL(geminicli.AIStudioBaseURL)` and passes `validateUpstreamBaseURL`.
The request sets `Content-Type: application/json` and `x-goog-api-key`, calls `account.ApplyHeaderOverrides`, and applies a proxy only when both `ProxyID` and `Proxy` exist.

Three mapping inputs can carry a configured `models/` prefix: the Composite target, the channel target, and the account target.
Each strips the prefix at its own target output. Without a strip, a prefixed target misses the bare fallback price and bills zero.

### Responses and usage

The service never writes `c.Writer`. It returns `GeminiDecisionsForwardResult` or an error.
The handler writes every client response, as `handler/gateway_systemone.go` does.

The handler submits one mandatory usage task before writing or projecting an accepted 2xx response.
The task copies `result.ForwardResult`, hashes `req.clientBody`, and keeps no response body.
Usage fields come from `clientRequestedUsageFields(c, channelMapping, requestedBillingModel, result.UpstreamModel)`.
The handler removes a leading `models/` from both `OriginalModel` and `ChannelMappedModel`.
`UsageLog.Model` records the effective pre-account model (default `gemini-decision-1`).
`UsageLog.UpstreamModel` records the actual forwarded target, and `UpstreamEndpoint` records `/v1beta/decisions`.

For native `/v1beta/decisions`, the handler writes the upstream status and raw body unchanged with `Content-Type: application/json`.
It never forwards the upstream `Content-Type` or other upstream headers.
The service keeps upstream headers in `ForwardResult` metadata only so the native usage path reads the configured request-ID header.

For bridged `/v1/systemone`, `TranslateDecisionsResponse` projects only the requested question IDs and drops extra answer IDs.
It preserves exact JSON numbers, verifies or synthesizes each `type` tag, and checks numeric `noul` or `score` values.
It also requires nonempty string `choice` values and fills `usage` from `result.Usage`.

When `answers` is empty and `prompt_feedback` carries a non-blank `block_reason`, it returns `ErrDecisionsPromptBlocked`.
The handler marks `service.MarkOpsRequestScopedError(c, "invalid_request_error")` with no `response_error` event and writes Anthropic HTTP 400.
An empty `{}` or `null` `prompt_feedback` with no answers, or any invalid answer, calls `RecordDecisionsResponseError` and writes HTTP 502 without replay.

A terminal native upstream error writes `GeminiDecisionsUpstreamError` status and body as JSON.
A terminal bridged upstream error keeps status 400, 413, or 422 and maps other statuses to 502.
It writes the fixed message `Decisions upstream rejected the request`.
Failover exhaustion uses `handleGeminiFailoverExhausted` on native requests and nil-guarded `handleFailoverExhausted` or `handleFailoverExhaustedSimple` on bridged requests.
Native exhaustion mapping and configured passthrough rules remain active on bridged failover exhaustion.

`ParseUsage` reads only the top-level snake_case `usage` object:

| Gateway field | Source |
| --- | --- |
| `InputTokens` | `max(total_input_tokens - total_cached_tokens, 0)` |
| `CacheReadInputTokens` | `total_cached_tokens` |
| `OutputTokens` | `total_output_tokens + total_thought_tokens` |

### Pricing

The fallback price is $0.10 per million input tokens and per million cache-read tokens. Output costs zero.
Google bills all Decisions input at one rate, so cached tokens keep the full input price.
`getFallbackPricing` matches the exact bare name `gemini-decision-1`, as it does for `jev-latest`.
Group, channel, and dynamic prices keep native precedence over the fallback.

Bridged `/v1/systemone` requests follow the actual group policy and configured `billing_model_source` with no hidden override.
Without a channel override, `UsageLog.Model = gemini-decision-1` bills $0.10 per million input tokens.
When a channel sets `requested`, or `channel_mapped` without a mapping, a `jev-latest` request uses the native `jev-latest` fallback ($0.042 per million).
In that configuration, `UsageLog.Model` still records `gemini-decision-1`, and `RestrictModels` checks the same `jev-latest` model.
When a channel sets `upstream`, `RestrictModels` checks the forwarded target while native `RecordUsage` still prices `UsageLog.Model`.

### Text controls

`ExtractText` takes the decoded request map. Moderation decodes the body once. Prompt audit passes its existing root map.

It returns text from a plain `input` string and from `type == "text"` blocks.
It also returns question `instructions` and `criteria` text in sorted key order via `slices.Sorted(maps.Keys(...))`.
It skips media `data`, media `uri`, and other fields inside media blocks.
In `extractContentModerationInputCore`, `case "gemini_decisions"` assigns `ExtractText` to `parts` and appends it to non-nil `keywordParts`.
Both semantic and keyword outputs retain literal `<system-reminder>` text, matching native `typesafe_systemone`.
Bridged `/v1/systemone` requests reuse upstream `typesafe_systemone` moderation and prompt audit on `clientBody`.

### Diagnostics

Decisions code adds no log field with the API key, the request body, or prompt text.
Inherited `opsErrorLogger` and `RateLimitService` diagnostics keep their native behavior. See [Diagnostics](./logging-guidelines.md).

Ops events use kinds `response_error`, `http_error`, and `failover`. Each event carries `AccountName`, `ProxyID`, and `ProxyName`.
Reuse the native billed and unbilled disconnect logs. Record a received upstream error status before returning a cancellation. Keep existing response-error and prompt-block events.

`http_error` and `failover` use the sanitized native upstream message.
`RecordDecisionsResponseError` writes a fixed `response_error` message (`Cannot read Decisions response` or `Cannot translate Decisions response`).

## 4. Validation & Error Matrix

| Condition | Outcome |
| --- | --- |
| Body read timeout or memory budget exhausted | Native HTTP 408 or HTTP 503 from `handleRequestBodyReadError`. No upstream request. |
| Native invalid JSON, non-object body, or blank `model` | Google HTTP 400. No scheduling. |
| Native wrong group platform | Google HTTP 400 before scheduling. |
| Bridge wrong group platform | Anthropic HTTP 404 (`not_found_error`) before scheduling. |
| Bridge invalid model, `stream: true`, `assets`, unknown key, invalid `state`, or invalid `instructions`/`criteria` | Anthropic HTTP 400 (`invalid_request_error`). No scheduling. |
| No account available before any failover | `classifyNoAccountErrorFromGin` and `classifySelectionFailureError` set status and type. Handler marks capacity unless model is missing. |
| Selected account is not eligible | Release its slot and exclude it without a switch charge. |
| Selected non-excluded account fails deferred moderation | Release an acquired slot once, write Google or Anthropic HTTP 403, and stop without forwarding or failover. |
| Upstream 400, 413, or 422 | Read via `s.readUpstreamErrorBody`. Return `GeminiDecisionsUpstreamError` without account-state change or failover. Bridge keeps status with fixed message. |
| Other non-2xx status | Read the bounded body and check `ctx.Err()`. Then call `RateLimitService.HandleUpstreamError` once. After its policy gates, an official Gemini API-key 429 uses the upstream subsecond parser only when the existing reset parser has no result. |
| Failover status or account disabled by policy | Return `UpstreamFailoverError` with bounded error body. Handler selects another account. |
| Other terminal non-2xx status | Return `GeminiDecisionsUpstreamError`. Native writes upstream status and body. Bridge writes HTTP 502 with fixed message. |
| Transport error | Pass the original error to `handleUpstreamTransportError`. Do not resend on the same account. |
| All switches used | Native calls `handleGeminiFailoverExhausted`. Bridge calls nil-guarded `handleFailoverExhausted` or `handleFailoverExhaustedSimple`. |
| Complete 2xx body, then client cancellation | When non-stream drain is enabled, a client disconnect starts the configured bounded wait for the current upstream attempt. A complete 2xx body produces one mandatory usage task. Do not start another attempt or write a disconnected response. Record status 499 when the response is uncommitted. |
| 2xx body unreadable, oversized, malformed, `null`, or paired with a transport error | Call `RecordDecisionsResponseError` once. Return a non-failover error. No replay. |
| Bridge 2xx with empty `answers` and non-blank `prompt_feedback.block_reason` | Submit mandatory usage. Call `MarkOpsRequestScopedError` with no `response_error`. Return Anthropic HTTP 400. |
| Bridge 2xx with empty/null `prompt_feedback` and empty `answers`, or missing/mismatched answer | Submit mandatory usage. Call `RecordDecisionsResponseError`. Return Anthropic HTTP 502 without replay. |

## 5. Good / Base / Bad Cases

Good: a Composite group routes `{"model":"models/gemini-decision-1"}` to Gemini and records `gemini-decision-1`.
Good: an account-owned Composite route claiming `models/gemini-decision-1 -> custom-decision-1` selects the account with the raw key and restricts and bills the bare key.
Good: the handler skips ten Vertex and OAuth accounts, and one API key account serves the request with one switch.
Good: 800,000 uncached and 200,000 cached input tokens cost exactly $0.10 at the fallback price.

Base: a pure TypeSafe group with absent instructions, structured descriptions, or extensions stays on native `GatewayHandler.SystemOne` and forwards byte-exact JSON.
Base: an unmapped native Decisions request with a bare model forwards the original body and returns the upstream body unchanged.
Bad: a bridge request forwards `jev-latest` to Google or copies extra unrequested answer IDs to a System One client.
Bad: an empty `prompt_feedback: {}` object suppresses upstream SLA attribution as a client safety block.
Bad: a native `/v1beta/decisions` request loses an explicit account mapping target because of a bridge-only alias rule.

## 6. Tests Required

All five business suites live directly under the flat `tests/` directory of the plugin:

| Suite | Native package | Assertion points |
| --- | --- | --- |
| [Protocol](../../../plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go) | `internal/pkg/geminidecisions` | Model boundary, opaque rewrite, snake_case usage, text boundaries, System One request/response translation, extra-answer drop, `block_reason` checks |
| [Service](../../../plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go) | `internal/service` | Eligibility, URL and headers, native mapping target preservation, client errors, failover, non-replay, transport errors, pricing, semantic and keyword moderation |
| [Handler](../../../plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go) | `internal/handler` | Native/bridge flows, deferred moderation and failover reuse, bare/prefixed Composite claims, four-source restrictions, safety blocks, projection errors, billing policy, TypeSafe preservation |
| [Routes](../../../plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go) | `internal/server/routes` | Google auth, body allowlist, Composite body restoration, System One platform dispatch, ambiguous ownership fallback, duplicate-key rejection, full-stack bridge 200, endpoint metadata |
| [Prompt audit](../../../plugins/gemini-decisions/tests/test_gemini_decisions_prompt_audit_test.go) | `internal/securityaudit` | Text extraction without media data or addresses |

All five suites declare `//go:build unit`. The service fixture uses a real `RateLimitService`.
Run all five suites and repository checks through `python3 scripts/build.py`.

## 7. Wrong vs Correct

Wrong: remove `models/` from `GeminiDecisionsOwnershipModel` before account selection.
Correct: keep the raw public key for account ownership and lookup, and remove `models/` only on targets and billed keys.

Wrong: apply bridge `jev-latest` canonicalization to native `/v1beta/decisions` requests.
Correct: run `resolveDecisionsUpstreamModel` only when `decisionsBridgeRestrictionFromContext` is present.

Wrong: classify empty `prompt_feedback: {}` as a client safety block.
Correct: require a non-blank `block_reason` string before calling `MarkOpsRequestScopedError` and returning HTTP 400.

Wrong: copy unknown upstream answers into a projected System One response.
Correct: project only the requested question IDs and drop extra keys.

Wrong: retry the same account with a backoff timer after 429 or 5xx, or write responses inside `ForwardDecisions`.
Correct: send one request per account, return results or errors, and let the handler write every response.

Wrong: pass the upstream `Content-Type` to `c.Data` or call `RateLimitService.HandleUpstreamError` before checking 400, 413, and 422.
Correct: write `application/json`, and return client errors 400, 413, and 422 before mutating account state.

Wrong: omit `rejectSelectedAccountIfModerated` in `serveDecisions` or leave `keywordParts` empty in `extractContentModerationInputCore`.
Correct: run the selected-account moderation gate immediately after selection, and feed `ExtractText` to both `parts` and non-nil `keywordParts`.
