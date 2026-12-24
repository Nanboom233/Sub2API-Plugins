# Plugin Census: `plugins/gemini-decisions`

Read-only census for `12-25-gemini-decisions-prefix-and-pricing` (submodule `plugins/gemini-decisions`, base HEAD `46cbab21564ec914e53e107cff19f99be1d6b63e`, working-tree patch 1,460 lines after Round 1).

## 1. Patch Layout (`plugins/gemini-decisions/patches/gemini-decisions.patch`, 11 `diff --git` sections)

- Modified (8): `handler/endpoint.go` (`:1`), `securityaudit/prompt_snapshot.go` (`:937`), `server/routes/gateway.go` (`:959`), `server/routes/prompt_audit_route_coverage_test.go` (`:1038`), `service/billing_service.go` (`:1059`), `service/content_moderation_input.go` (`:1089`), `service/gateway_forward.go` (`:1122`), `service/ratelimit_service.go` (`:1444`).
- New files (`new file mode 100644`, 3): `handler/gemini_decisions_handler.go` (`:26`), `pkg/geminidecisions/decisions.go` (`:474`), `service/gemini_decisions_service.go` (`:1147`).
- Regeneration requires `git apply --index --binary` (or `git add -A`) and `git diff --cached -U3 --binary` to keep all 3 new files.

## 2. Working-Tree Patch Anchors and Upstream `v0.2.32` Contracts

### 2.1 `pkg/geminidecisions/decisions.go`
- `patch:585`: `const GeminiDecisionsModel = "gemini-decision-1"` (consumers: `systemOneBaseModel` `:675`, `resolveDecisionsUpstreamModel` `:1420`).
- `patch:588-593`: `IsJevModel` rejects empty/padded strings and checks `len > 4` with case-insensitive `"jev-"` prefix.
- `patch:608-678`: `TranslateSystemOneRequest(body []byte, resolvedModel string)` trims `resolvedModel` (`:626`) and calls `systemOneBaseModel(root["model"], resolvedModel)` (`:627`), which checks structure and `jev-*` (`:658-670`), returns `resolvedModel` (`:671-673`), `GeminiDecisionsModel` for `IsJevModel(bodyModel)` (`:674-676`), or `clientModel` (`:677`).
- Upstream `/v1` Composite middleware (`server/routes/gateway.go:768-773` -> `RewriteCompositeRequestModel` -> `ResetRequestBody`) already rewrites top-level `"model"` in `/v1/systemone` bodies to `decision.UpstreamModel` whenever they differ, and `WithCompositeRouteDecision` sets `ResolvedUpstreamModel` only for single-target routes (`service/composite_platform.go:94-113`). On every reachable `/v1/systemone` request, `bodyModel` equals `resolvedModel`, making `resolvedModel` redundant in `TranslateSystemOneRequest` and `systemOneBaseModel`.

### 2.2 `handler/gemini_decisions_handler.go`
- `patch:112-115`: Native `GeminiV1BetaDecisions` overrides `baseModel` from `ResolvedUpstreamModelFromContext`. Must stay because `/v1beta` middleware (`server/routes/gateway.go:789-830`) never rewrites the body.
- `patch:152-153`: `SystemOneDecisions` reads `ResolvedUpstreamModelFromContext` solely for `TranslateSystemOneRequest`.
- `patch:172-176`: `serveDecisions` doc comment states `Billing and the inflight estimate use the effective model`, contradicting `patch:227`.
- `patch:180-196`: `effectiveModel` applies channel mapping (`:180-185`). `requestedBillingModel` starts as `req.clientModel` (`:187`) and on `req.systemOne` recovers bare public model via `strings.TrimPrefix(clientRequestedModel(c, req.clientModel), "models/")` (`:194`).
- `patch:227`: `tokenInflightEstimate(req.baseModel, req.wireBody)` passes pre-channel `req.baseModel`. Upstream `billing_inflight_reservation.go:480-498` (`inflightBillingModelCandidates`) resolves channel mapping internally from `req.Model` and takes `max([mapped, original])` (8 of 11 upstream callers including `gateway_systemone.go:101,:126`). Keep `patch:227` unchanged.
- `patch:261`: `classifyNoAccountErrorFromGin(..., effectiveModel, req.clientModel, service.PlatformGemini)`. Upstream `no_account_error.go:124-186` does not read `RequestedPublicModelFromContext` and formats `displayModel` into the 404 message. On bridged explicit Composite routes, `/v1` middleware rewrote the body so `req.clientModel` leaks the upstream model, while `requestedBillingModel` (`:187,:194`) already holds the bare public alias on both native and bridged routes.

### 2.3 `service/billing_service.go` & Load-Bearing Bridge Components
- `patch:1067-1074`, `:1083-1085`: Exact `"gemini-decision-1"` and `"gemini-decision-2"` `$0.10 / 1M` input and cache-read (`$0` output) fallback pricing. Upstream `getFallbackPricing` ends with `return nil` (`billing_service.go:1707`) with no generic `gemini` catch-all.
- Unchanged load-bearing components: `gateway.go` (`patch:976-1033`, `narrowCompositeDecisionForSystemOne`, `gemini-plugins.md:13`), `gemini_decisions_service.go` (`patch:1368-1443`, `decisionsBridgeRestriction`, `GeminiDecisionsOwnershipModel` `gemini-plugins.md:19`, `resolveDecisionsUpstreamModel` `gemini-plugins.md:20`, `resolveDecisionsRestrictionModel`), and both `gateway_forward.go` restriction hooks (`patch:1130-1143`).

## 3. Existing Test Anchors (`plugins/gemini-decisions/tests/`)

- `TranslateSystemOneRequest` appears ONLY in `test_gemini_decisions_protocol_test.go` (`:115,:181,:208,:281`, field `:119`). Zero handler or routes tests pass a `ResolvedUpstreamModel` differing from an unrewritten `/v1/systemone` body.
- `test_gemini_decisions_protocol_test.go`: `:155,:158,:161,:164,:225` produce identical results without `resolved`. Row `:176` tests an unreachable `resolved != body` state and must be removed.
- `test_gemini_decisions_handler_test.go`: `serveOwnedSystemOne` (`:986-995`) and explicit-route body-rewrite setup (`:1149-1156`) provide the fixture for a bridged Composite `model_not_found` display test (`decisionsWireError` `:530-539` returns `wire.Error.Message`).
- `test_gemini_decisions_service_test.go`: `:315-357` verifies `"gemini-decision-1"` and `"gemini-decision-2"` fallback pricing, remote catalog override, and `nil` fallback for `"models/gemini-decision-*"` and `"gemini-decision-3"`.
