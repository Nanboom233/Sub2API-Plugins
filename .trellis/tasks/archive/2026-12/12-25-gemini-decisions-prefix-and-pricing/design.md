# Technical Design: Remove System One Model Allowlist, Simplify Bridge Plumbing, and Add gemini-decision-2 Fallback Pricing

Implements `prd.md` in `plugins/gemini-decisions/patches/gemini-decisions.patch` and `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`. Patch citations refer to working-tree `gemini-decisions.patch` (`research/plugin-census.md`).

## 1. End-to-End Data-Flow Completeness

### Flow A: `POST /v1/systemone` Admission, Translation, and No-Account Display

1. **Routing (unchanged)**: Upstream `/v1` `compositeTargetPlatformMiddleware` (`server/routes/gateway.go:704,:768-773`) invokes `narrowCompositeDecisionForSystemOne` (`patch:998-1033`), stores `CompositeRouteDecision`, and rewrites `"model"` in the body to `decision.UpstreamModel` when they differ. `gateway.go` (`patch:976-982`) routes Gemini-platform `/v1/systemone` to `SystemOneDecisions` (`patch:123`).
2. **Validation & Base Resolution (`patch:152-153`, `patch:608-678`)**:
   - `SystemOneDecisions` calls 1-arg `geminidecisions.TranslateSystemOneRequest(body)` without reading `ResolvedUpstreamModelFromContext`.
   - `TranslateSystemOneRequest(body []byte)` calls `systemOneBaseModel(root["model"])`.
   - Guards: reject missing/non-string/blank raw model, reject leading/trailing whitespace (`gemini-plugins.md:14`), strip at most one `"models/"` into `clientModel`, reject empty/inner-padded/double-prefixed remainders, and reject bare case-insensitive `"jev-"` and `"models/jev-*"`.
   - Selection: return `(clientModel, GeminiDecisionsModel, nil)` if `IsJevModel(bodyModel)` (`gemini-plugins.md:20`), else `(clientModel, clientModel, nil)`. Marshal `wireBody` with `model: baseModel` (`patch:642-646`).
3. **Shared `serveDecisions` (`patch:172-420`)**:
   - `effectiveModel` applies channel mapping to `req.baseModel` (`:180-185`).
   - `requestedBillingModel` is `req.clientModel` on native (`:187`) and `strings.TrimPrefix(clientRequestedModel(c, req.clientModel), "models/")` on bridge (`:194`).
   - `reserveInflightBalance` (`:227`) keeps `tokenInflightEstimate(req.baseModel, req.wireBody)` because upstream `inflightBillingModelCandidates` (`billing_inflight_reservation.go:480-498`) maps channels internally and takes `max([mapped, original])`. Doc comment (`:174-175`) is updated to match.
   - `classifyNoAccountErrorFromGin` (`:261`) receives `effectiveModel` as `routingModel` and `requestedBillingModel` as `displayModel`. Native routes keep identical behavior. Bridged explicit Composite routes report the bare public client alias instead of the rewritten upstream model.
   - `ForwardDecisions` and `resolveDecisionsUpstreamModel` (`patch:1229-1424`) stay unchanged.

### Flow B: Fallback Pricing (`billing_service.go`, `patch:1059-1088`)

1. `initFallbackPricing` (`:1067-1074`) registers one shared `&ModelPricing{InputPricePerToken: 0.10 / 1_000_000, CacheReadPricePerToken: 0.10 / 1_000_000}` (`0` output) under `"gemini-decision-1"` and `"gemini-decision-2"`.
2. `getFallbackPricing` (`:1083-1085`) matches exact `modelLower == "gemini-decision-1" || modelLower == "gemini-decision-2"` and returns `s.fallbackPrices[modelLower]`. Remote catalog takes precedence. `"models/gemini-decision-*"` and `"gemini-decision-3"` return `nil`.

## 2. Abstraction and Boundary Census

### Changed / Removed Items

| Item | Kind | Location | Responsibility & Justification |
| --- | --- | --- | --- |
| `(*GatewayHandler).SystemOneDecisions` | Handler hunk (changed) | `gemini_decisions_handler.go` (`patch:152-153`) | Removes dead `ResolvedUpstreamModelFromContext` read and calls 1-arg `TranslateSystemOneRequest(body)`. |
| `(*GatewayHandler).serveDecisions` | Handler hunk + comment (changed) | `gemini_decisions_handler.go` (`patch:172-176`, `:261`) | Aligns doc comment with `:227` pre-channel inflight input and passes `requestedBillingModel` as `displayModel` at `:261`. |
| `TranslateSystemOneRequest` | Exported fn signature + body + comment (changed) | `decisions.go` (`patch:608-651`) | Changes to `TranslateSystemOneRequest(body []byte) (clientModel, baseModel string, wireBody []byte, questionTypes map[string]string, err error)`. Single caller (`patch:153`) and single test file (`protocol_test.go`). |
| `systemOneBaseModel` | Private fn signature + body (changed) | `decisions.go` (`patch:653-678`) | Changes to `systemOneBaseModel(raw json.RawMessage) (clientModel, baseModel string, err error)`. Removes allowlist and dead `resolvedModel` branch while keeping structural and `jev-*` guards. |
| `systemOneModelError` | Private fn (removed) | `decisions.go` (deleted Round 1) | Deleted with the allowlist it formatted. |
| `(*BillingService).initFallbackPricing` | Method hunk (changed) | `billing_service.go` (`patch:1067-1074`) | Registers shared `$0.10 / 1M` pricing for `"gemini-decision-1"` and `"gemini-decision-2"`. |
| `(*BillingService).getFallbackPricing` | Method hunk (changed) | `billing_service.go` (`patch:1083-1085`) | Exact-key fallback lookup for `"gemini-decision-1"` and `"gemini-decision-2"`. |

### Kept Unchanged Items

| Item | Location | Owner | Why It Stays Unchanged |
| --- | --- | --- | --- |
| `GeminiV1BetaDecisions` (`:112-115`), `decisionsRequest`, `:227` | `gemini_decisions_handler.go` (`patch:56-119`, `:227`) | `internal/handler` | `/v1beta` never rewrites body (`:112-115` load-bearing), and `:227` matches upstream `billing_inflight_reservation.go:480-498`. |
| `GeminiDecisionsModel`, `IsJevModel`, `ExtractModel`, `systemOneWireQuestion` | `decisions.go` (`patch:496-607`) | `pkg/geminidecisions` | Default `jev-*` target (`"gemini-decision-1"`), alias predicate, native extractor, and wire question schema stay valid. |
| `decisionsBridgeRestriction`, `GeminiDecisionsOwnershipModel`, `resolveDecisionsUpstreamModel`, `resolveDecisionsRestrictionModel` | `gemini_decisions_service.go` (`patch:1368-1443`) | `internal/service` | Required for raw ownership selection (`gemini-plugins.md:19`), channel restrictions, Composite claims, and non-`jev` safety (`gemini-plugins.md:20`). |
| `CompositeRouteDecision`, `narrowCompositeDecisionForSystemOne`, `BillingService`, `ModelPricing` | `gateway.go` (`patch:959-1037`), `billing_service.go` (`patch:1059-1088`) | `internal/server/routes`, `internal/service` | Preserves Composite TypeSafe isolation (`gemini-plugins.md:13`) and existing pricing types. |

No new types, interfaces, constants, files, or dependencies are added.

## 3. Freeze-Ready Contract

1. **1-Arg Translation & No Allowlist**: `TranslateSystemOneRequest(body []byte)` and `systemOneBaseModel(raw json.RawMessage)` take no `resolvedModel` parameter and enforce no allowlist. `systemOneModelError` stays deleted. `SystemOneDecisions` calls `TranslateSystemOneRequest(body)`.
2. **Structural & Alias Guards**: Reject missing, non-string, blank, padded raw models, `"models/"` empty/inner-padded/double-prefixed remainders, bare case-insensitive `"jev-"`, and `"models/jev-*"`. Return `GeminiDecisionsModel` for `IsJevModel(bodyModel)` and `clientModel` otherwise.
3. **Bridged No-Account Display & Inflight Contract**: `serveDecisions` passes `requestedBillingModel` as `displayModel` at `patch:261`, keeps `tokenInflightEstimate(req.baseModel, req.wireBody)` at `patch:227`, and aligns its doc comment at `patch:174-175`.
4. **Exact Fallback Pricing**: Register and match only `"gemini-decision-1"` and `"gemini-decision-2"` at `$0.10 / 1M` input and cache-read (`0` output). Return `nil` for `"models/gemini-decision-*"` and `"gemini-decision-3"`.
5. **Patch & Test Hygiene**:
   - Edit only `plugins/gemini-decisions/patches/gemini-decisions.patch` and `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`.
   - Apply the current working-tree patch in `/tmp` `v0.2.32` via `git apply --index --binary` (keeping all 3 `new file mode 100644` files), apply edits, run `gofmt -w`, `git add -A`, and `git diff --cached -U3 --binary`. Confirm all 11 sections stay intact with hunk-body changes (vs `HEAD`) confined to `gemini_decisions_handler.go`, `decisions.go`, and `billing_service.go`, pass `git apply --check --binary` on pristine `v0.2.32`, and move `/tmp` dir to Trash.
   - Update `protocol_test.go` to 1-arg calls without duplicate rows. In `handler_test.go`, verify bridged explicit Composite `model_not_found` by asserting status `404`, error type `"model_not_found"`, and model identifier identity (`strings.Contains(msg, "public-decision")` and `!strings.Contains(msg, "gemini-decision-2")`) without matching error prose (`testing.md:24`).
6. **Verification**: Standalone plugin and combined parent `UPSTREAM_TAG=v0.2.32 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 scripts/build.py`, plus `git diff --check`, `gofmt -l`, and `git status --short`.

## 4. Conditional Add-on B and Rollback

- **Add-on B**: Platform-independent Go with zero OS syscalls, C ABI, or storage schema changes, verified via cross-platform `scripts/build.py` compilation (`linux-amd64`, `linux-arm64`, `darwin-arm64`) and Go suites.
- **Rollback**: Revert modified patch and test files inside `plugins/gemini-decisions`.
