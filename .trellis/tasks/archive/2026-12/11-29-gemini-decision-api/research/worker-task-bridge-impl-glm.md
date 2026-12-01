# Implementation Task (GLM-5.4 max): `POST /v1/systemone` → Gemini Decisions Routing

Read these files first and follow EVERY detail strictly:
1. `.trellis/tasks/11-29-gemini-decision-api/prd.md` (especially R9, AC8)
2. `.trellis/tasks/11-29-gemini-decision-api/design.md` (especially Architecture & Section 5)
3. `.trellis/tasks/11-29-gemini-decision-api/implement.md` (Section 6)
4. `.trellis/tasks/11-29-gemini-decision-api/research/plan-audit-gpt.md`
5. Current `plugins/gemini-decisions/patches/gemini-decisions.patch` and the 5 test files under `plugins/gemini-decisions/tests/`

Base upstream commit: pristine Sub2API `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`.
Clone into `/tmp/sub2api-v026-bridge-impl` via unauthenticated HTTPS (`git -c credential.helper= clone --depth 1 --branch v0.2.26 https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-impl`) and verify `git rev-parse HEAD`. Apply the existing `plugins/gemini-decisions/patches/gemini-decisions.patch` as your starting point. Do NOT use `gh` or authenticated Git.

## Scope & Strict Anti-Bloat Rules

Stay strictly within the **existing 8 patched files** (0 new upstream files, 0 edits to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `billing_service.go`, `content_moderation_input.go`, `prompt_snapshot.go`, `wire.go`, `wire_gen.go`, or frontend; **0 overlap** with `codex-candy-eval`, `gemini-signature-rectifier`, or `sub2api-quota-extension`).

Edit ONLY these 5 files in the patch:

1. **`backend/internal/server/routes/gateway.go`** (at `POST /systemone`, line ~220):
   - Dispatch to `h.Gateway.SystemOneDecisions(c)` when `getGroupPlatform(c) == service.PlatformGemini`; otherwise call unmodified `h.Gateway.SystemOne(c)`.
   - Keep pure TypeSafe, Composite→TypeSafe (including mixed groups with empty/wildcard Gemini `model_mapping` or ambiguous claims), and other platforms on unmodified native `h.Gateway.SystemOne`.

2. **`backend/internal/handler/endpoint.go`**:
   - Extend the existing Gemini branch to `inbound == EndpointGeminiV1BetaDecisions || inbound == EndpointSystemOne` → `EndpointGeminiV1BetaDecisions`.
   - Do NOT call `setActualUpstreamEndpoint` in the handler (`ops_error_logger.go` already resolves effective platform and calls `DeriveUpstreamEndpoint`).

3. **`backend/internal/pkg/geminidecisions/decisions.go`**:
   - Add `ErrDecisionsPromptBlocked`, `TranslateSystemOneRequest(body []byte, resolvedModel string) (clientModel, baseModel string, wireBody []byte, questionTypes map[string]string, err error)`, and `TranslateDecisionsResponse(responseBody []byte, questionTypes map[string]string, responseModel string, inputTokens, outputTokens int) ([]byte, error)` (with clean Go contract comments).
   - **NO custom `json.NewDecoder` duplicate-key walker**: decode exact-key `map[string]json.RawMessage` with stdlib `json.Unmarshal` (which already rejects trailing garbage; `RejectConflictingRequestFields` middleware already rejects nested duplicate/case-conflict keys). Reject any key outside each fixed allowed key set (top level: `model`, `state`, `questions`, `stream`; per question: `type`, `instructions`, `criteria`; `noul.criteria`: `true`, `false`).
   - Model admission: accept exact `"jev-latest"`, `"gemini-decision-1"`, `"models/gemini-decision-1"`, or a model whose `models/`-stripped value equals non-empty `resolvedModel` (reject whitespace-padded or blank models with error). `clientModel` is bare (`models/` stripped). `baseModel` is `resolvedModel` if non-empty and `!= "jev-latest"`, else `"gemini-decision-1"`. Write `"model": baseModel` in `wireBody`.
   - `stream`: `true` → error `"typesafe system one does not support streaming"`; `false`/`null`/absent → drop; non-boolean → error.
   - `assets` or any unknown top-level/question/`noul.criteria` key → error.
   - `state`: string → verbatim `input`; object/array → `json.Compact` into a JSON string `input` (preserving exact numbers); missing/`null`/primitive → error.
   - `questions`: non-empty JSON object; `type` exact `"noul"`, `"choice"`, or `"score"`; `instructions` required non-blank string (`strings.TrimSpace != ""`, reject absent/`null`/non-string).
   - `criteria`:
     - `noul`: optional/`null` (omitted); if object, only `true`/`false` keys; string values (including `""`; `null` omitted) renamed to `true_description`/`false_description`; non-string or extra keys → error (omit empty `criteria` object if both keys were `null`/absent).
     - `choice`: required JSON object; string values kept (including `""`), `null` → `""`; non-string non-null values → error.
     - `score`: required non-empty JSON array of non-blank strings (`strings.TrimSpace != ""`); non-string or blank elements → error.
   - Do NOT duplicate Google's question/choice/score counts or key-charset rules.
   - `TranslateDecisionsResponse`:
     - Must decode a JSON object (`null`/non-object → error).
     - Check `prompt_feedback`: if present and is a non-null JSON object `{...}` and `answers` is absent/null/empty `{}` → return `ErrDecisionsPromptBlocked`. (`"prompt_feedback": null` with empty `answers` returns ordinary error → 502.)
     - Verify every requested question ID exists in `answers` and decodes as a JSON object. If `"type"` is present, verify it equals expected type; if `"type"` is absent, synthesize `"type": expectedType` in the output answer object (preserving all other fields and exact JSON numbers via `json.RawMessage`).
     - Validate exact JSON value types on each answer: `noul` → `noul` field is a JSON number token (not string/bool/null); `score` → `score` field is a JSON number token; `choice` → `choice` field is a non-empty JSON string.
     - Build `{"model": responseModel, "answers": ..., "usage": {"input_tokens": inputTokens, "output_tokens": outputTokens}}` using `inputTokens`/`outputTokens` from `ForwardDecisions`'s `result.Usage` (do NOT re-parse `usage`).

4. **`backend/internal/service/gemini_decisions_service.go`**:
   - Add exported `RecordDecisionsResponseError(c *gin.Context, account *Account, statusCode int, requestID, message string)` (with contract comment) and reuse it in `ForwardDecisions` (replacing the inline `response_error` event block at lines ~106-118) AND in `SystemOneDecisions`.
   - Do NOT add `ChannelHasExplicitModelPricing` or any hidden billing-source override. Keep `ForwardDecisions` behavior unchanged.

5. **`backend/internal/handler/gemini_decisions_handler.go`**:
   - Extract ONE shared `serveDecisions(c, apiKey, subject, reqLog, req)` using a plain `decisionsRequest` struct (`clientBody`, `wireBody`, `clientModel`, `baseModel`, `wireModel`, `systemOne bool`, `questionTypes map[string]string`). No 6-closure wrapper/interface.
   - Preserve ALL explicit Google error types (`googleErrorWithType`, `googleConcurrencyError`, `handleGeminiFailoverExhausted`) and exact behavior on `/v1beta/decisions`!
   - Keep `tokenInflightEstimate(req.baseModel, req.wireBody)` (no `/v1beta/decisions` regression; uses `"gemini-decision-1"` on bridge).
   - Keep single-attempt / zero same-account retry limit / no-503-exclusion-reset loop contract intact.
   - Keep `resolvedModel, _ := service.ResolvedUpstreamModelFromContext(c.Request.Context())` resolved in each entry handler (NOT inside `serveDecisions`).
   - Add `(h *GatewayHandler) SystemOneDecisions(c *gin.Context)`:
     - Auth/subject/body read via `handleRequestBodyReadError` + `h.errorResponse(c, status, "invalid_request_error", message)`.
     - Defense-in-depth platform check: `effectiveAPIKeyPlatform(c, apiKey) != service.PlatformGemini` → `h.errorResponse(c, http.StatusNotFound, "not_found_error", "System One is only available for TypeSafe and compatible Composite groups")`.
     - Run `geminidecisions.TranslateSystemOneRequest(clientBody, resolvedModel)`; on error → `h.errorResponse(c, http.StatusBadRequest, "invalid_request_error", err.Error())`.
     - Run `checkSecurityAudit` once on `clientBody` with `clientRequestedModel(c, clientModel)` and `service.ContentModerationProtocolTypeSafeSystemOne` + `h.anthropicSecurityAuditError`; call `setOpsRequestContext(c, clientRequestedModel(c, clientModel), false)`.
     - Call `serveDecisions`.
   - Inside `serveDecisions`:
     - Normalize leading `"models/"` on `channelUsageFields.OriginalModel`.
     - On accepted 2xx `result`, submit mandatory usage (`submitMandatoryUsageRecordTask` + `RecordUsage`) using `result.ForwardResult` snapshot and `HashUsageRequestPayload(req.clientBody)` **BEFORE** `TranslateDecisionsResponse` (so usage is always recorded even if translation fails or client cancels).
     - On `req.systemOne` 2xx:
       - `responseModel := result.UpstreamModel`; if empty use `result.Model`.
       - Call `geminidecisions.TranslateDecisionsResponse(result.Body, req.questionTypes, responseModel, result.Usage.InputTokens+result.Usage.CacheReadInputTokens, result.Usage.OutputTokens)`.
       - If `errors.Is(err, geminidecisions.ErrDecisionsPromptBlocked)`: call `service.MarkOpsRequestScopedError(c, "invalid_request_error")`, write `h.errorResponse(c, http.StatusBadRequest, "invalid_request_error", "Decisions request was blocked by safety policy")`, return.
       - If any other translation error: call `service.RecordDecisionsResponseError(c, account, result.StatusCode, result.RequestID, "Cannot translate Decisions response")`, write `h.errorResponse(c, http.StatusBadGateway, "upstream_error", "Decisions response could not be represented in System One format")`, return.
       - Otherwise write `c.Data(result.StatusCode, "application/json", translated)`.
     - On `req.systemOne` terminal `*service.GeminiDecisionsUpstreamError`: keep status if 400/413/422, else `http.StatusBadGateway`, write `h.errorResponse(c, status, "upstream_error", "Decisions upstream rejected the request")`. Other non-failover errors → `h.errorResponse(c, http.StatusBadGateway, "upstream_error", "Decisions upstream request failed")`.
     - On `req.systemOne` failover exhausted: guard `if fs.LastFailoverErr != nil { h.handleFailoverExhausted(c, fs.LastFailoverErr, service.PlatformGemini, false) } else { h.handleFailoverExhaustedSimple(c, http.StatusBadGateway, false) }`.
     - On `req.systemOne` concurrency errors: `h.handleConcurrencyError(c, err, slot, false)`.

## Flat Native Go Tests (`plugins/gemini-decisions/tests/`, all `//go:build unit`)

Extend the existing flat suites (zero test files inside `patches/gemini-decisions.patch`):
- `test_gemini_decisions_protocol_test.go`: comprehensive table-driven tests for `TranslateSystemOneRequest` (model variants + Composite resolvedModel + whitespace/unknown rejection; `state` string/object/array exact-number compaction & invalid; `noul.criteria` rename, `null` omit, `""` allowed, extra/non-string rejected; `choice.criteria` `null→""`, `""` allowed, non-string rejected; `score.criteria` non-blank strings vs blank/non-string; `instructions` non-blank string vs absent/`null`/object/array; `stream: false/null` drop vs `stream: true` error; `assets`/unknown keys/lone non-canonical `"MODEL"`/`"TRUE"`/trailing JSON rejection) and `TranslateDecisionsResponse` (exact numbers, synthesized `"type"` when omitted upstream, `"type"` mismatch 502, non-number `noul`/`score` 502, empty/non-string `choice` 502, missing question ID 502, non-null `prompt_feedback` object + empty answers → `ErrDecisionsPromptBlocked`, `"prompt_feedback": null` + empty answers → 502, usage projection).
- `test_gemini_decisions_handler_test.go`:
  - Pure TypeSafe group calling `/v1/systemone` (including absent/null instructions, structured criteria, unknown extensions) stays on native handler and never calls `ForwardDecisions`.
  - Pure Gemini group + Composite→Gemini (including `jev-latest → gemini-decision-1` body rewrite) end-to-end: translated request sent to `/v1beta/decisions`, System One response returned with `model`, `answers`, `usage`, `Content-Type: application/json`, `InboundEndpoint=/v1/systemone`, `UpstreamEndpoint=/v1beta/decisions`, `QuotaPlatform=gemini`.
  - Terminal upstream 400/413/422 masked to fixed message preserving status; 500 masked to 502; 429 failover then success; 429 exhaustion with passthrough rule & nil-err fallback.
  - `prompt_feedback` block → HTTP 400 + mandatory usage recorded + `MarkOpsRequestScopedError` (no `response_error`).
  - Missing/mismatched answer and `"prompt_feedback": null` → HTTP 502 + `response_error` recorded + mandatory usage recorded + single upstream call (no replay).
  - Client cancellation after complete 2xx body still records mandatory usage.
  - Actual API-key group billing: no channel (`gemini-decision-1` `$0.10/1M` × group multiplier), explicit group/channel price override, and native billing-source policy (including `requested`/`channel_mapped`).
- `test_gemini_decisions_routes_test.go`:
  - `/v1/systemone` route dispatch: pure TypeSafe, pure Gemini, Anthropic 404, mixed Composite (TypeSafe + Gemini with empty `model_mapping` → stays TypeSafe using real ownership resolver!), mixed Composite (Gemini exact claim `jev-latest` → Gemini bridge), Composite `any` route `jev-latest → gemini`, `RejectConflictingRequestFields` middleware duplicate-key rejection on `/v1/systemone`, `groupModelAllowlist`, and `DeriveUpstreamEndpoint` for `/v1/systemone` under both `PlatformTypeSafe` (`/v1/systemone`) and `PlatformGemini` (`/v1beta/decisions`).

## Verification Gates

1. Export `plugins/gemini-decisions/patches/gemini-decisions.patch` (0 test files in patch, 0 file overlap with other 3 plugins, LF clean, 0 trailing whitespace).
2. Verify standalone `git apply --binary --check`, 4-plugin lexical apply (`codex-candy-eval` → `gemini-decisions` → `gemini-signature-rectifier` → `sub2api-quota-extension`), and `git diff --check` on pristine `v0.2.26`.
3. Run `gofmt -d` on all touched Go files and all 5 test suites.
4. In the patched temp tree, run BOTH:
   - 5-package Decisions tests + `go vet -tags=unit`:
     `go test -tags=unit -count=1 -run 'Test(Decisions|GeminiDecisions)' ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`
     `go vet -tags=unit ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`
   - Upstream TypeSafe System One regression tests:
     `go test -tags=unit -count=1 ./internal/pkg/typesafe`
     `go test -tags=unit -count=1 -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes`
5. Run standalone build (`UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in `plugins/gemini-decisions`) AND argument-free combined build (`python3 -B scripts/build.py` in root). Confirm both exit 0, Darwin arm64 `-version` = `0.2.26`, and all 20 binaries are strictly newer than latest source edit.
6. Move temporary `/tmp` trees to `~/.Trash`. Keep `.vscode/`, root `README.md`, and `.trellis/spec/` untouched. Do NOT commit, push, or create any remote repo.
7. Write a concise report with exact before/after metrics, test counts, and build timestamps to `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report-bridge.md`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
