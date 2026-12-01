# Design: Gemini Decisions API Plugin (`plugins/gemini-decisions`)

References: [prd.md](prd.md), [Google Decisions spec](research/google-decisions-api-spec.md), [upstream audit](research/upstream-v026-and-plugin-architecture.md), [seam verification](research/anti-bloat-seam-verification.md), [System One bridge DeepSeek audit](research/systemone-bridge-deepseek.md), [System One bridge GLM audit](research/systemone-bridge-glm.md), [GPT plan audit](research/plan-audit-gpt.md).

## Architecture & File Boundaries

All production changes live in `plugins/gemini-decisions/patches/gemini-decisions.patch` (10 files total: 3 new production files, 6 edited production files, and 1 existing upstream route-coverage test fixture updated per `.trellis/spec/backend/directory-structure.md:85`) and touch **zero** files patched by `codex-candy-eval`, `gemini-signature-rectifier`, or `sub2api-quota-extension`.

| Upstream file | New / Edit | Responsibility |
| --- | --- | --- |
| `backend/internal/pkg/geminidecisions/decisions.go` | New | Pure-stdlib helpers: `GeminiDecisionsModel`, `ErrDecisionsPromptBlocked`, `ExtractModel`, `RewriteModel`, `ParseUsage`, `ExtractText`, `TranslateSystemOneRequest`, `TranslateDecisionsResponse` |
| `backend/internal/handler/gemini_decisions_handler.go` | New | Shared `serveDecisions` scheduling/billing core, `GeminiV1BetaDecisions` (Google envelope), and `SystemOneDecisions` (Anthropic/System One envelope) |
| `backend/internal/service/gemini_decisions_service.go` | New | `IsGeminiDecisionsAccount`, `(s *GatewayService) GeminiDecisionsExclusions`, `RecordDecisionsResponseError`, `WithDecisionsBridgeRestriction`, `GeminiDecisionsOwnershipModel`, `(s *GeminiMessagesCompatService) ForwardDecisions`, `GeminiDecisionsForwardResult`, `GeminiDecisionsUpstreamError` |
| `backend/internal/server/routes/gateway.go` | Edit | Register `POST /decisions` under `/v1beta`; add narrow Composite body fallback on `/v1beta/decisions`; dispatch `POST /systemone` to `SystemOneDecisions` when `getGroupPlatform(c) == service.PlatformGemini` |
| `backend/internal/handler/endpoint.go` | Edit | Add `EndpointGeminiV1BetaDecisions = "/v1beta/decisions"` and map both `/v1beta/decisions` and Gemini-served `/v1/systemone` to it |
| `backend/internal/service/billing_service.go` | Edit | Add `fallbackPrices["gemini-decision-1"]` (`0.10 / 1_000_000` input and cache-read, `0` output) and exact bare-name branch in `getFallbackPricing` |
| `backend/internal/service/content_moderation_input.go` | Edit | Add `"gemini_decisions"` case calling `geminidecisions.ExtractText` |
| `backend/internal/securityaudit/prompt_snapshot.go` | Edit | Add `"gemini_decisions"` case calling `geminidecisions.ExtractText` |
| `backend/internal/service/gateway_forward.go` | Edit | Add two 3-line context-gated bridge restriction hooks in `checkChannelPricingRestriction` and `isUpstreamModelRestrictedByChannel` |
| `backend/internal/server/routes/prompt_audit_route_coverage_test.go` | Edit (upstream fixture) | Classify `"/decisions"` and add `"gemini_decisions_handler.go"` to `"/systemone"` so unfiltered `internal/server/routes` tests pass |

Unmodified upstream files (zero overlap guarantee): `gemini_messages_compat_service.go`, `gemini_v1beta_handler.go`, `gateway_scheduling.go`, `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `account_test_service_typesafe.go`, `wire.go`, `wire_gen.go`, `admin.go`, `admin_account.go`, and all `frontend/` files.

## Data Flow & Contracts

### 1. Request Entry & Middleware (`gateway.go`, `gemini_decisions_handler.go`)

```text
POST /v1beta/decisions
 -> /v1beta middleware chain (256 MiB bodyLimit, requestID, opsErrorLogger,
    endpointNorm, APIKeyAuthWithSubscriptionGoogle, groupModelAllowlist,
    rejectConflictingFields, compositeGeminiTarget [+body fallback], requireGroupGoogle)
 -> GatewayHandler.GeminiV1BetaDecisions
```

- `compositeGeminiTarget` (`gateway.go:636`): when `compositeGeminiModelFromParams` is empty and the path is `/v1beta/decisions`, extract model via `requestmodel.FromBodyForRoute` (and restore `c.Request.Body`), normalize leading `models/` for routing lookup, and keep `groupModelAllowlist` unchanged ahead of it.
- Handler reads body once, validates top-level JSON object and non-empty string `model` via `geminidecisions.ExtractModel(body)` (returns `bodyModel`), and strips optional leading `models/` once at the boundary. Invalid JSON or blank `model` returns native Google HTTP 400 (`googleError`).
- Platform gate: allow `PlatformGemini` groups or Composite groups whose resolved target platform is `PlatformGemini`; reject others with Google HTTP 400 before scheduling (mirrors `gateway_systemone.go:71`).
- Security audit & content moderation run before scheduling with protocol identifier `"gemini_decisions"`.
- Pricing time freeze (`WithGatewayTokenRequestPricing`), Composite upstream model resolution (`ResolvedUpstreamModelFromContext`), channel mapping (`ResolveChannelMappingAndRestrict` on `effectiveModel`), user concurrency slot (`wrapReleaseOnDone`), `CheckBillingEligibility`, and inflight balance reservation mirror `gateway_systemone.go:85-115`.

### 2. Eligibility & Stateless Selection (`gemini_decisions_service.go`)

- Eligibility predicate: `IsGeminiDecisionsAccount(a *Account) bool` returns `a != nil && a.Platform == PlatformGemini && a.Type == AccountTypeAPIKey`.
  - Vertex Express API-key accounts have `Type == AccountTypeServiceAccount` (`vertex_service_account.go:62-70`), so this excludes Vertex SA, Vertex Express API Key, Gemini OAuth/Code Assist, and Antigravity without extra DB fields or hostname checks.
- Pre-selection exclusions: `GeminiDecisionsExclusions(ctx, effectiveGroupID)` mirrors `GeminiExplicitCacheExclusions` (`gemini_cached_content.go:1216-1232`) on the scheduler's effective group.
- Handler passes `mergeAccountIDSets(eligibilityExclusions, failoverState.FailedAccountIDs)` to `SelectAccountWithLoadAwareness` with empty `sessionHash` and `metadataUserID` (stateless, matching `systemone`). Eligibility exclusions never increment switch counters, mutate account health, or get cleared on failover reset.
- After selection, the handler rechecks `IsGeminiDecisionsAccount` once, as `gemini_cached_contents_handler.go` does, then releases and reselects without a switch charge. `ForwardDecisions` does not repeat this check. It still requires a nonempty `api_key`.

### 3. Upstream Forwarding, Errors, Usage & Non-Replay (structured like `gateway_systemone.go`)

- Model: the handler extracts `bodyModel` once and strips `models/` at the boundary. Every later step uses the bare model, including usage records via `clientRequestedUsageFields`. Effective upstream model = Composite/channel-mapped model, then `account.GetMappedModel`. `ForwardDecisions` calls `geminidecisions.RewriteModel` only when `bodyModel` differs from the upstream model.
- URL: `baseURL := account.GetGeminiBaseURL(geminicli.AIStudioBaseURL)` -> `s.validateUpstreamBaseURL(baseURL)` -> `strings.TrimRight(baseURL, "/") + "/v1beta/decisions"`.
- Request: `POST`, `Content-Type: application/json`, `x-goog-api-key: apiKey`, `account.ApplyHeaderOverrides(ctx, req.Header)`, executed via `s.httpUpstream.Do(req, proxyURL, account.ID, account.Concurrency)`.
- One attempt per selected account. No same-account retry, backoff timer, or retry ops event. The handler failover loop handles retries on other accounts.
- The service returns a result or an error and never writes `c.Writer`. The handler writes every client response, as `handler/gateway_systemone.go` does.
- Errors:
  - Transport errors: pass the original error to `handleUpstreamTransportError` and return its result at once.
  - Non-2xx: read bounded error body via `s.readUpstreamErrorBody(resp)` and immediately close `resp.Body`. Check `ctx.Err()` before mutating account state. Return 400/413/422 (inline status check) with the upstream status and body first (no account-state change or failover). For other statuses call `RateLimitService.HandleUpstreamError` once, then return `UpstreamFailoverError` with the read body or `*GeminiDecisionsUpstreamError`, as `handleSystemOneErrorResponse` does.
  - Ops events carry account and proxy attribution fields, as `gateway_systemone.go` does.
  - Private-data boundary (`logging-guidelines.md`, revised after review): Decisions code adds no log field with `x-goog-api-key`, request bodies, or prompt text. Inherited `opsErrorLogger` and `RateLimitService` diagnostics keep native behavior. Use synthetic credentials in all tests.
- 2xx response & non-replay:
  - Bounded read via `ReadUpstreamResponseBody` and close `resp.Body` immediately. Any accepted-response failure (transport error with a response, unreadable, oversized, non-object, or malformed usage) takes one path: record one fixed `response_error` ops event and return a non-failover error.
  - A complete body with valid usage returns a result even if the client context is canceled. The handler records mandatory usage.
  - Decode only top-level `usage` via `geminidecisions.ParseUsage(respBody)`:
    - `InputTokens = max(total_input_tokens - total_cached_tokens, 0)`
    - `CacheReadInputTokens = total_cached_tokens`
    - `OutputTokens = total_output_tokens + total_thought_tokens`
  - The handler writes the upstream status and raw body verbatim with a fixed `Content-Type: application/json`. It forwards no upstream headers, as `handler/gateway_systemone.go` does. Terminal upstream errors use `GeminiDecisionsUpstreamError` (status and body).
  - Record usage via `submitMandatoryUsageRecordTask` + `GatewayService.RecordUsage` (endpoint `/v1beta/decisions`, bare requested model, upstream model, `ForwardResult` snapshot only).

### 4. Pricing (`billing_service.go`) & Text Controls (`geminidecisions.ExtractText`)

- `billing_service.go`: add `fallbackPrices["gemini-decision-1"]` with `InputPricePerToken` and `CacheReadPricePerToken` both `0.10 / 1_000_000` (no output price), and an exact bare-name `modelLower == "gemini-decision-1"` branch in `getFallbackPricing`, as `jev-latest` does. Dynamic LiteLLM pricing and configured channel/group prices still win automatically.
- `geminidecisions.ExtractText(root map[string]any) []string`: walks decoded `input` (string, single object, or array — keeping only `type == "text"` `text` fields, ignoring `image`/`audio`/`video`/`document` `data` and `uri`) and `questions` values (`instructions` string or `text` blocks + `criteria` string, array, or sorted map values). Wired into both `content_moderation_input.go` and `prompt_snapshot.go` under `"gemini_decisions"`.

### 5. `POST /v1/systemone` → Gemini Decisions Bridge

- **Route dispatch (`server/routes/gateway.go:220`)**:
  ```go
  gateway.POST("/systemone", func(c *gin.Context) {
      if getGroupPlatform(c) == service.PlatformGemini {
          h.Gateway.SystemOneDecisions(c)
          return
      }
      h.Gateway.SystemOne(c)
  })
  ```
  `PlatformTypeSafe` groups, `PlatformComposite` groups resolving to TypeSafe (including mixed groups where Gemini accounts have empty/wildcard `model_mapping` or both platforms claim exact `jev-latest`), and non-Gemini platforms stay on unmodified native `GatewayHandler.SystemOne`. A Composite group where only Gemini explicitly claims exact `"jev-latest"` in `model_mapping` (previously rejected 404 by native TypeSafe) now intentionally enters the Gemini bridge.
- **Endpoint derivation (`handler/endpoint.go:237`)**: extend the existing Gemini branch to `inbound == EndpointGeminiV1BetaDecisions || inbound == EndpointSystemOne` → `EndpointGeminiV1BetaDecisions`. Do not add a redundant `setActualUpstreamEndpoint` call (`ops_error_logger.go:1174-1175, 1213, 2108-2113` already resolves Composite target / group platform and calls `GetUpstreamEndpoint` -> `DeriveUpstreamEndpoint` even on pre-selection errors).
- **Single shared handler core (`gemini_decisions_handler.go`)**:
  - Extract `serveDecisions(c, apiKey, subject, req)` shared by `GeminiV1BetaDecisions` and `SystemOneDecisions`.
  - Pass a plain `decisionsRequest` (`clientBody`, `wireBody`, `clientModel`, `baseModel`, `wireModel`, `systemOne bool`, `questionTypes map[string]string`); preserve explicit error types (`googleErrorWithType`, `googleConcurrencyError`, `handleGeminiFailoverExhausted` on `/v1beta/decisions` vs `h.errorResponse`/`h.errorResponseWithCode`, `h.handleConcurrencyError`, `h.handleFailoverExhausted`/`Simple` on `/v1/systemone`). Keep native Decisions' single-attempt / zero-retry-limit / no-503-exclusion-reset loop contract unchanged.
  - Keep `clientBody` (original request bytes for moderation/audit and `HashUsageRequestPayload`) separate from `wireBody` (forwarded Decisions JSON).
  - Resolve `resolvedModel, _ := service.ResolvedUpstreamModelFromContext(c.Request.Context())` inside each entry handler (not inside `serveDecisions`) so Composite `any` routes `jev-latest → gemini` with empty/same upstream model do not overwrite `baseModel` (`"gemini-decision-1"`) back to `"jev-latest"`.
  - `SystemOneDecisions` admission runs before `serveDecisions`:
    1. Defense-in-depth platform check: `effectiveAPIKeyPlatform(c, apiKey) == service.PlatformGemini`, else native Anthropic 404 (`not_found_error`). Body read failures use `handleRequestBodyReadError` + `h.errorResponse(c, status, "invalid_request_error", message)`. (Inherited middleware writers from `RejectConflictingRequestFields` and `groupModelAllowlist` remain unchanged before the handler.)
    2. Read `resolvedModel, _ := service.ResolvedUpstreamModelFromContext(c.Request.Context())` and call `geminidecisions.TranslateSystemOneRequest(clientBody, resolvedModel)` (which trims/strips `models/` from `resolvedModel` internally):
       - Decode the root object into exact-key `map[string]json.RawMessage` with `json.Unmarshal`, then decode nested `state`, `questions`, and `criteria` from raw values (stdlib `json.Unmarshal` already rejects trailing tokens/garbage; `RejectConflictingRequestFields` middleware already rejects nested duplicate and case-conflicting keys at `pkg/requestmodel/conflict.go:52-65`). Reject any key outside each fixed allowed key set (which also catches lone non-canonical spellings like `"MODEL"` or `"TRUE"`).
       - Accepts exact `"jev-latest"`, `"gemini-decision-1"`, `"models/gemini-decision-1"`, or a model whose `models/`-stripped value equals `resolvedModel` (when `resolvedModel != ""`, handling `compositeTarget` body rewrites); rejects whitespace-padded or blank models with HTTP 400.
       - Rejects `stream: true` (`typesafe system one does not support streaming`), `assets`, and unknown top-level, question, or `noul.criteria` keys with HTTP 400; drops `stream: false/null`.
       - `state`: string → verbatim `input`; object/array → `json.Compact` string `input` (preserves exact numbers); `null`/primitive/missing → 400.
       - `questions`: non-empty object; `type` in `{"noul", "choice", "score"}`; `instructions` required non-blank string (`strings.TrimSpace != ""`, rejects absent/`null`/object/array with 400).
       - `criteria`:
         - `noul`: optional/`null` (omitted); if object, only `true`/`false` keys allowed, string values (including `""`; `null` omitted) renamed to `true_description`/`false_description`; non-string values or extra keys → 400.
         - `choice`: required object; string descriptions kept verbatim (including `""`), `null` → `""`; non-string non-null values → 400.
         - `score`: required non-empty array of non-blank strings (`strings.TrimSpace != ""`); non-string or blank elements → 400.
       - Do not duplicate Google's question/choice/score count or key-charset limits (Google returns 400, which never mutates account state or fails over).
       - Returns `(clientModel, baseModel, wireBody, questionTypes, err)` where `clientModel` is bare (`models/` stripped), `baseModel` is `"gemini-decision-1"` (or `resolvedModel` when non-empty and not `"jev-latest"`), and `wireBody` carries `"model": baseModel` (`wireModel = baseModel`).
    3. Moderation & prompt audit run once on `clientBody` using `clientRequestedModel(c, clientModel)`, `service.ContentModerationProtocolTypeSafeSystemOne`, and `h.anthropicSecurityAuditError` (zero new moderation/audit code); `setOpsRequestContext` uses the same model.
- **Forwarding, ownership/restriction alignment, response projection, non-replay & mandatory usage**:
  - `serveDecisions` runs channel mapping directly on `req.baseModel`. For `req.systemOne`, it keeps `selectionModel` on the raw public key returned by `service.GeminiDecisionsOwnershipModel(ctx)` (preserving `models/`-prefixed Composite claims for both `load_batch=false` and `load_batch=true`), strips one leading `"models/"` from `requestedBillingModel`, and attaches `service.WithDecisionsBridgeRestriction(ctx, requestedBillingModel, effectiveModel, channelMapping)` so `gateway_forward.go`'s two 3-line hooks (`checkChannelPricingRestriction` and `isUpstreamModelRestrictedByChannel`) check the bare billed model for `requested`/`channel_mapped`/`response_model` and the per-account forwarded target for `upstream` (while native `RecordUsage` continues pricing `result.Model`, without affecting non-bridge requests).
  - `serveDecisions` then runs user concurrency (`h.handleConcurrencyError` when `req.systemOne`), billing eligibility, inflight reservation via `tokenInflightEstimate(req.baseModel, req.wireBody)`, `GeminiDecisionsExclusions`, stateless selection on `selectionModel`, single post-selection `IsGeminiDecisionsAccount` check, and `ForwardDecisions(ctx, c, account, effectiveModel, req.wireModel, req.wireBody)`. `ForwardDecisions` applies `resolveDecisionsUpstreamModel` (direct account mapping → channel mapping over claim → raw public-key claim target → restore `effectiveModel`, falling back to `gemini-decision-1` only if `effectiveModel` is empty or `jev-latest`) ONLY when bridge restriction context is present; native `/v1beta/decisions` retains verbatim `account.GetMappedModel(model)`.
  - On accepted 2xx `result`:
    - Submit mandatory usage via `submitMandatoryUsageRecordTask` + `RecordUsage` using `result.ForwardResult` snapshot BEFORE response translation (so usage is always recorded even if translation fails or the client cancels after body read — never replay an accepted 2xx call).
    - Normalize leading `"models/"` on both `channelUsageFields.OriginalModel` and `channelUsageFields.ChannelMappedModel` (for Composite requests where `RequestedPublicModelFromContext` retains `models/`).
    - Preserve the actual API key group's native billing policy without hidden source overrides (`RecordUsage` applies the group's multipliers, group/channel model prices, and configured `billing_model_source`; without a channel or under default/mapped/upstream sources, `result.Model` = effective pre-account model `effectiveModel` bills `gemini-decision-1` at `$0.10 / 1M`; if an admin explicitly configures `requested` or unmapped `channel_mapped` on a pure Gemini group with `jev-latest` and no custom price, native fallback semantics apply).
    - `UsageLog.Model` = `result.Model` (effective pre-account model, default `"gemini-decision-1"`); `UsageLog.UpstreamModel` = `result.UpstreamModel` (actual forwarded target); `UsageLog.RequestedModel` = bare client model; `InboundEndpoint` = `/v1/systemone`; `UpstreamEndpoint` = `/v1beta/decisions`; `QuotaPlatform` = `apiKey`'s effective group platform (`gemini`).
    - `geminidecisions.TranslateDecisionsResponse(result.Body, req.questionTypes, responseModel, inputTokens, outputTokens)`:
      - `responseModel` = `result.UpstreamModel` (fallback `result.Model`); `inputTokens = result.Usage.InputTokens + result.Usage.CacheReadInputTokens`; `outputTokens = result.Usage.OutputTokens` (reuses `ForwardDecisions`'s `ParseUsage` counts without re-parsing `usage`).
      - If `prompt_feedback` carries a non-blank `block_reason` string and `answers` is missing/empty: call `service.MarkOpsRequestScopedError(c, "invalid_request_error")` (`service/ops_upstream_context.go:168-173`, excluding client safety blocks from upstream SLA) and return `ErrDecisionsPromptBlocked` → handler writes Anthropic HTTP 400 (`invalid_request_error`, fixed message `"Decisions request was blocked by safety policy"`). (Empty `{}` or `null` `prompt_feedback` with empty `answers` falls through to 502 below.)
      - Project ONLY requested `questionTypes` IDs (dropping extra answer IDs while keeping additional fields inside each requested answer object). Validate every requested question ID is present in `answers`; if `"type"` is present, verify it matches the requested type, and if `"type"` is absent, synthesize `"type": expectedType`. Verify exact JSON value types (`noul`/`score`: JSON number token, not string/null; `choice`: non-empty JSON string). Preserve exact JSON numbers via `json.RawMessage`. On missing/mismatched answer: call `service.RecordDecisionsResponseError(c, account, result.StatusCode, result.RequestID, "Cannot translate Decisions response")` (shared exported helper in `gemini_decisions_service.go`, also reused by `ForwardDecisions`) and write Anthropic HTTP 502 (`upstream_error`, fixed message `"Decisions response could not be represented in System One format"`).
      - Otherwise emit `{"model": responseModel, "answers": <projected raw answers map>, "usage": {"input_tokens": inputTokens, "output_tokens": outputTokens}}` with `Content-Type: application/json`.
  - On terminal `*service.GeminiDecisionsUpstreamError`: keep status for `400/413/422`, map others to `502`, write Anthropic `{"type":"error","error":{"type":"upstream_error","message":"Decisions upstream rejected the request"}}` (sanitized upstream text stays in ops only, matching native `handler/gateway_systemone.go:228-236`).
  - On failover exhausted: align with native `handler/gateway_systemone.go:160-164, 211-225` — guard `if fs.LastFailoverErr != nil { h.handleFailoverExhausted(c, fs.LastFailoverErr, service.PlatformGemini, false) } else { h.handleFailoverExhaustedSimple(c, http.StatusBadGateway, false) }` (preserves native Anthropic exhaustion mapping and passthrough rules without nil dereference).

## Anti-Bloat Cuts & Trade-Offs

- **Cut**: 200-line Decisions schema validator (Google upstream validates `input`/`questions`/`criteria` and returns exact 400 errors; cutting avoids drift when Google extends Decisions).
- **Cut**: Full `answers`/`prompt_feedback` response deserialization, `ListModels`/`GetModel` fake fallback entries, new DB columns/credentials, frontend modal edits, DI/Wire changes, hostname/path probing, and generic Gemini family price guessing.
- **Trade-off**: Multimodal media moderation (image/audio/video binary analysis) is explicitly excluded; only text fields in multimodal requests are moderated/audited to avoid scanning base64 strings.

## Submodule Layout & Rollback

- Submodule at `plugins/gemini-decisions`, initialized from `plugins/sub2api-plugin-template` build kit (no `README.md`), registered in `.gitmodules` with `url = https://github.com/Nanboom233/sub2api-gemini-decisions`.
- Flat business tests in `plugins/gemini-decisions/tests/` (never inside `patches/gemini-decisions.patch`).
- Rollback: remove the `.gitmodules` entry and `plugins/gemini-decisions` directory (and revert spec edits in `.trellis/spec/backend/`). Zero impact on existing plugins or database schema.
