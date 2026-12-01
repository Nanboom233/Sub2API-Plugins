# Consolidated Rework Task (GLM-5.4 max): Fix Bridge Review Blockers, Redundancy Cuts & Test Gaps

Target worker: `t2k4` (`GLM-5.4 max`)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: Sub2API `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules (Mandatory)
- Do NOT edit `.trellis/spec/`, root `README.md`, or `.vscode/`.
- Do NOT run `git commit`, `git push`, or create any remote repo. Use unauthenticated HTTPS (`git -c credential.helper= ...`) if cloning upstream.
- Do NOT let any subagent run `hc send`. Only you send the final summary via `hc send t1w2 '...'`.
- Clean up all temporary directories under `/tmp` by moving them to `/Users/minami/.Trash/...` before reporting done.
- Do NOT edit `backend/internal/handler/gateway_systemone.go`, `backend/internal/service/gateway_systemone.go`, or `backend/internal/pkg/typesafe/*`.
- Do NOT touch any file patched by `codex-candy-eval`, `gemini-signature-rectifier`, or `sub2api-quota-extension`.

## 1. Fix Blocking Bug B1: Composite Exact Gemini Ownership Claim Returns 503

### Root Cause (Reproduced Live)
Configure a Composite group with a Gemini API-key account whose `model_mapping` is `{"jev-latest": "gemini-decision-1"}` and send `POST /v1/systemone` with `{"model": "jev-latest", ...}`:
- The production ownership resolver resolves Gemini with `CompositeRouteSourceAccount`.
- `SystemOneDecisions` currently canonicalizes `baseModel` to `"gemini-decision-1"` and passes `"gemini-decision-1"` into `SelectAccountWithLoadAwareness`.
- Inside `backend/internal/service/composite_platform.go:236`, the scheduler reconstructs `PublicModel = requestedModel` (`"gemini-decision-1"`), and `backend/internal/service/gateway_scheduling.go:2632` requires an exact ownership claim for `"gemini-decision-1"` — rejecting the account that claimed `"jev-latest"` (`eligible=0`, `model_unsupported=1` → HTTP 503 with zero upstream calls).
- With `load_batch=true`, account model support also rejects `"gemini-decision-1"` against `{"jev-latest": "gemini-decision-1"}`.

### Required Root-Cause Fix
1. First inspect pristine `v0.2.26` `backend/internal/service/composite_platform.go` (around line 236) and `backend/internal/service/gateway_scheduling.go` (around line 2632 and the `load_batch=true` path) so you verify every detail of both scheduler modes.
2. Preserve the public ownership key (`selectionModel`) separately from `effectiveModel` (billing/canonical model), `wireModel`, and inflight estimate:
   - In `serveDecisions`, compute `selectionModel := effectiveModel`.
   - When `req.systemOne` is true and `decision, ok := service.CompositeRouteDecisionFromContext(c.Request.Context())` satisfies `ok && decision.Matched && decision.Source == service.CompositeRouteSourceAccount`:
     - If `pub := strings.TrimPrefix(strings.TrimSpace(decision.PublicModel), "models/"); pub != ""` -> set `selectionModel = pub`.
   - Pass `selectionModel` to `SelectAccountWithLoadAwareness` (keeping `tokenInflightEstimate(req.baseModel, req.wireBody)`, `ResolveChannelMappingAndRestrict` on `req.baseModel`, and `result.Model = effectiveModel`).
   - Also check whether any other call in `serveDecisions` (e.g., `checkAccountWaitPlan` or `CheckBillingEligibility` or scheduler helpers) reads the selection model vs effective model; keep billing and inflight estimation on `req.baseModel` / `effectiveModel`, and account selection on `selectionModel`.
3. In `ForwardDecisions` (`backend/internal/service/gemini_decisions_service.go`), resolve `upstreamModel` cleanly without breaking existing callers:
   - Check direct account mapping on `model` first (`mapped := strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(model)), "models/")`).
   - If `mapped == "" || mapped == model` AND `decision, ok := CompositeRouteDecisionFromContext(ctx)` has `ok && decision.Matched && decision.Source == CompositeRouteSourceAccount`:
     - Let `pub := strings.TrimPrefix(strings.TrimSpace(decision.PublicModel), "models/")`.
     - If `pub != "" && pub != model`: check `pubMapped := strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(pub)), "models/")`.
     - If `pubMapped != "" && pubMapped != "jev-latest"` (avoid ever forwarding `"jev-latest"` to Google `/v1beta/decisions` if an admin wrote an identity claim `{"jev-latest": "jev-latest"}`), use `pubMapped`.
   - Fall back to `model` if still empty.
   - Verify all 4 cases:
     - `{"jev-latest": "gemini-decision-1"}` → selects account, sends `"gemini-decision-1"`, `result.Model = "gemini-decision-1"`, `result.UpstreamModel = "gemini-decision-1"`.
     - `{"jev-latest": "custom-decision-target"}` → selects account, sends `"custom-decision-target"`, `result.Model = "gemini-decision-1"`, `result.UpstreamModel = "custom-decision-target"`.
     - `{"jev-latest": "jev-latest"}` → selects account, falls back to `"gemini-decision-1"` upstream (never sends `"jev-latest"` to Google).
     - Pure Gemini group or `CompositeRouteSourceExplicit` with account `{"gemini-decision-1": "gemini-decision-1"}` → `selectionModel = effectiveModel = "gemini-decision-1"`, selects account normally.

## 2. Fix Blocking Bug B2: Upstream Prompt-Audit Route Coverage Test Fails on Unfiltered 5-Package Run

### Root Cause (Observed `exit 1`)
Unfiltered `go test -tags=unit -count=1 ./internal/server/routes` fails `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage` (`backend/internal/server/routes/prompt_audit_route_coverage_test.go:73`):
`Error: Should be empty, but was [/decisions]`.

### Required Fix
Per `.trellis/spec/backend/directory-structure.md:85` ("When a native contract changes, patch its existing upstream test fixtures as needed", same pattern as `sub2api-quota-extension` patching 3 existing upstream `*_test.go` fixtures; verified 0 overlap with the other 3 plugins):
- Patch existing upstream `backend/internal/server/routes/prompt_audit_route_coverage_test.go` in `plugins/gemini-decisions/patches/gemini-decisions.patch`:
  1. Add `"/decisions": {"gemini_decisions_handler.go"},` to the `audited` map.
  2. Add `"gemini_decisions_handler.go"` to the `"/systemone"` entry in the `audited` map.
- Do NOT add any new plugin test files to the patch (only this 2-line update to the existing upstream contract fixture).
- Verify that the **UNFILTERED** 5-package command passes completely (`exit 0`):
  `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`

## 3. Apply Mechanical Redundancy Cuts (~30 Lines) & Robustness Fixes

In `backend/internal/pkg/geminidecisions/decisions.go`:
1. **Replace `sortedKeys` and the 2 manual sort blocks in `ExtractText`** with `slices.Sorted(maps.Keys(...))`:
   - Remove `sortedKeys` helper (8 lines), remove the 2 manual key-collection+`sort.Strings` blocks in `ExtractText`, remove `"sort"` import, add `"maps"` import.
2. **Use a wire struct for translated questions** instead of per-question `map[string]json.RawMessage` + per-question `json.Marshal`:
   ```go
   type systemOneWireQuestion struct {
       Type         string          `json:"type"`
       Instructions json.RawMessage `json:"instructions"`
       Criteria     json.RawMessage `json:"criteria,omitempty"`
   }
   ```
   Use `Questions map[string]systemOneWireQuestion` in the outbound request body struct. Keep `Instructions` and `Criteria` as `json.RawMessage` so exact numbers/strings stay verbatim.
3. **Simplify `stream` decode**: decode present `stream` directly into `var stream bool` (`json.Unmarshal` already handles `null` as `false` and rejects non-booleans).
4. **Wrap `question %q: %w` once** in `translateSystemOneQuestions`, letting `translateSystemOneQuestion` and the 3 criteria helpers return concise bare errors without repeating `question %q:` ~15 times.
5. **N1 Robustness — Project ONLY requested `questionTypes` keys in `TranslateDecisionsResponse`**:
   - Build `projected := make(map[string]json.RawMessage, len(questionTypes))` and populate ONLY the requested `questionTypes` IDs (do NOT copy unvalidated extra unknown answer keys from upstream).
   - This both eliminates the extra full-map copy and prevents relays from injecting unvalidated extra answer keys into System One clients.
6. **N2 Robustness — Require non-empty `block_reason` inside `prompt_feedback` for `ErrDecisionsPromptBlocked`**:
   - Decode non-null `prompt_feedback` object for `block_reason` string (`struct { BlockReason string `json:"block_reason"` }`).
   - Return `ErrDecisionsPromptBlocked` ONLY when `len(answers) == 0` AND `strings.TrimSpace(feedback.BlockReason) != ""`.
   - When `prompt_feedback` is `{}` (empty object) or `null` or absent and `answers` is empty, fall through to the missing-answer error (which returns HTTP 502 + `RecordDecisionsResponseError` + mandatory usage, no replay).
7. **S7 + S8 Polish**:
   - Update stale package comment at top of `decisions.go` (it now also translates the System One bridge protocol) and stale comment on `EndpointGeminiV1BetaDecisions` in `backend/internal/handler/endpoint.go` (it now identifies both native `/v1beta/decisions` and Gemini-bridged `/v1/systemone` requests).
   - In `systemOneBaseModel`, when `resolvedModel != ""` and `resolvedModel != "gemini-decision-1"` and `resolvedModel != "jev-latest"`, include `resolvedModel` in the model rejection error message.

In `backend/internal/handler/gemini_decisions_handler.go`:
8. **Remove unused `reqLog` parameter** from `serveDecisions` and its two call sites (`GeminiV1BetaDecisions` and `SystemOneDecisions`).

Do NOT touch `content_moderation.go`, do NOT collapse the double-unmarshal of `answers` (keep per-question-ID error diagnostics), and do NOT factor out the 20-line entry preamble between `GeminiV1BetaDecisions` and `SystemOneDecisions`.

## 4. Add Missing High-Value Tests (in `plugins/gemini-decisions/tests/`)

1. **B1 End-to-End Exact Gemini Ownership Claim (`test_gemini_decisions_handler_test.go`)**:
   - Using the real ownership resolver (`NewGatewayService` / production Composite route resolver) AND real scheduler, test BOTH `load_batch=false` AND `load_batch=true`:
     - Account `model_mapping = {"jev-latest": "gemini-decision-1"}` → resolves via `CompositeRouteSourceAccount`, reaches synthetic upstream with `"model": "gemini-decision-1"`, returns translated HTTP 200, and records usage (`Model = "gemini-decision-1"`, `RequestedModel = "jev-latest"`).
     - Account `model_mapping = {"jev-latest": "custom-decision-1"}` → reaches synthetic upstream with `"model": "custom-decision-1"`, returns translated HTTP 200 with `"model": "custom-decision-1"`, and records usage (`Model = "gemini-decision-1"`, `UpstreamModel = "custom-decision-1"`).
     - Account `model_mapping = {"jev-latest": "jev-latest"}` → selects account, sends `"model": "gemini-decision-1"` upstream (never `"jev-latest"`), returns HTTP 200.
2. **Ambiguous Both-Platforms Exact Claim (`test_gemini_decisions_routes_test.go`)**:
   - Composite group where BOTH a TypeSafe account AND a Gemini account claim exact `"jev-latest"` → stays on native `GatewayHandler.SystemOne` (TypeSafe).
3. **Full-Stack `RegisterGatewayRoutes` Bridge 200 (`test_gemini_decisions_routes_test.go`)**:
   - Send `POST /v1/systemone` through `RegisterGatewayRoutes` + middleware + `SystemOneDecisions` + synthetic upstream server → verify HTTP 200 translated System One JSON response end-to-end.
4. **Stronger Native TypeSafe Regression (`test_gemini_decisions_handler_test.go`)**:
   - Strengthen `TestGeminiDecisionsSystemOneNativeShapesStayNative` so it uses a TypeSafe account + synthetic upstream (or proves native TypeSafe forwarding executes and returns 200), rather than only asserting `NotEqual(400)`.
5. **Protocol & Billing Edge Cases (`test_gemini_decisions_protocol_test.go` & `test_gemini_decisions_handler_test.go`)**:
   - `state: ""` → forwarded as `input: ""`.
   - `noul.criteria: {"true": null, "false": null}` → `criteria` omitted in wire JSON.
   - `prompt_feedback: {"block_reason": "safety"}` with empty `answers` → `ErrDecisionsPromptBlocked` → handler 400 + `MarkOpsRequestScopedError` + mandatory usage (no `response_error`).
   - `prompt_feedback: {}` with empty `answers` → missing-answer error → handler 502 + `RecordDecisionsResponseError` + mandatory usage (no replay).
   - Extra unknown answer key returned by upstream → dropped from projected System One response (while valid requested answers still succeed even when `prompt_feedback` is present alongside non-empty answers).
   - Bridge `response_model` billing source check (and reuse `useDecisionsResolverBilling` helper in handler tests if clean).
   - Update model rejection error assertion for non-empty `resolvedModel`.

## 5. Verification Gates (ALL Mandatory Before Reporting)

1. Export updated `plugins/gemini-decisions/patches/gemini-decisions.patch` cleanly (9 files total: 8 production + 1 existing upstream `prompt_audit_route_coverage_test.go` fixture; 0 new plugin test files in patch; 0 overlap with the other 3 plugins).
2. On a pristine `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) tree:
   - Standalone `git apply --binary --check`, `git apply`, `git diff --check`.
   - Combined 4-plugin lexical `git apply --binary --check` + apply (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`), confirming 0 file overlap with the other 3 plugins.
   - `gofmt -l` returns empty for all patched Go files and all 5 plugin test files.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → **exit 0**!
   - 5-package `go vet -mod=readonly -tags=unit ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → **exit 0**!
   - TypeSafe & SystemOne regressions (`./internal/pkg/typesafe` + `-run 'SystemOne'` on `./internal/handler ./internal/service ./internal/server/routes`) → **exit 0**!
3. Run builds **sequentially** (never in parallel, to avoid transient git clone reset):
   - Standalone: `cd plugins/gemini-decisions && UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin `arm64` `-version` = `0.2.26`.
   - Combined: `cd /Users/minami/Code/S/Sub2API-Plugins && python3 -B scripts/build.py` → exit 0, 10 binaries, Darwin `arm64` `-version` = `0.2.26`.
   - Confirm all 20 binaries have mtime strictly newer than the latest edit in `plugins/gemini-decisions/`.
4. Move all temporary `/tmp` directories to `/Users/minami/.Trash/...`.
5. Update `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report-bridge.md` with exact updated line counts, before/after test counts, unfiltered 5-package test output summary, B1 (`load_batch=false` & `true`) & B2 evidence, and fresh build timestamps.
6. Notify coordinator: `hc send t1w2 '...'` with a concise factual summary.
