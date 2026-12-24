# Remove System One Model Allowlist, Simplify Bridge Plumbing, and Add gemini-decision-2 Fallback Pricing

## Goal

Update `plugins/gemini-decisions` to remove the `/v1/systemone` model allowlist and its dead `resolvedModel` plumbing, report the bare public client model on bridged Composite `model_not_found` errors, align `serveDecisions` comments with upstream inflight reservation behavior, and add an exact fallback price card for `gemini-decision-2` alongside `gemini-decision-1`.

## Deliverable Classification

- **Add-on A (UI, media, and document deliverables)**: Not applicable. Only plugin Go patch logic and plugin Go unit tests change.
- **Add-on B (Cross-platform, compiled, and external-runtime targets)**: Bound. `plugins/gemini-decisions/patches/gemini-decisions.patch` compiles into Go server binaries and is verified via `python3 scripts/build.py`.

## Background and Confirmed Facts

Primary-source facts live in `research/plugin-census.md`:
1. Native `POST /v1beta/decisions` has no model allowlist and keeps its `ResolvedUpstreamModelFromContext` read (`patch:112-115`) because `/v1beta` middleware never rewrites the body.
2. Bridged `POST /v1/systemone` sits behind `/v1` Composite middleware (`server/routes/gateway.go:768-773`), which already rewrites `"model"` in the body to `decision.UpstreamModel`. Without an allowlist, threading `resolvedModel` into `TranslateSystemOneRequest` and `systemOneBaseModel` is dead plumbing.
3. In `serveDecisions`, `classifyNoAccountErrorFromGin` (`patch:261`) passes `req.clientModel` as `displayModel`. On bridged explicit Composite routes, `req.clientModel` holds the rewritten upstream model, whereas `requestedBillingModel` (`patch:187,:194`) holds the bare public client alias on both native and bridged routes.
4. Upstream `inflightBillingModelCandidates` (`billing_inflight_reservation.go:480-498`) resolves channel mapping internally from `req.Model`. `tokenInflightEstimate(req.baseModel, req.wireBody)` (`patch:227`) stays unchanged, and `serveDecisions`'s comment (`patch:174-175`) must match it.
5. `BillingService` (`patch:1067-1085`) needs exact fallback pricing (`$0.10 / 1M` input and cache-read, `$0` output) for `"gemini-decision-1"` and `"gemini-decision-2"` only.

## Requirements

- **R1 — Remove `/v1/systemone` allowlist and dead `resolvedModel` plumbing (`decisions.go`, `gemini_decisions_handler.go`)**:
  - Keep the allowlist and `systemOneModelError` removed.
  - Remove `resolvedModel` from `SystemOneDecisions` (`patch:152-153`), `TranslateSystemOneRequest(body []byte)` (`patch:616,:626-627`), and `systemOneBaseModel(raw json.RawMessage)` (`patch:656,:671-673`), updating `TranslateSystemOneRequest`'s doc comment.
  - Keep structural checks (reject missing, non-string, blank, padded raw models, `"models/"` empty/inner-padded/double-prefixed remainders) and `jev-*` rules (reject bare `"jev-"` and `"models/jev-*"`, map `IsJevModel(bodyModel)` to `GeminiDecisionsModel`, pass other models through as `clientModel`).
- **R2 — Fix bridged Composite no-account display model and comment (`gemini_decisions_handler.go`)**:
  - Pass `requestedBillingModel` as `displayModel` to `classifyNoAccountErrorFromGin` (`patch:261`).
  - Align `serveDecisions`'s doc comment (`patch:174-175`) with `patch:227` (`tokenInflightEstimate(req.baseModel, req.wireBody)` unchanged).
- **R3 — Add exact `"gemini-decision-2"` fallback price card (`billing_service.go`)**:
  - Register and match exact `"gemini-decision-1"` and `"gemini-decision-2"` at `$0.10 / 1M` input and cache-read (`$0` output). Return `nil` for `"models/gemini-decision-*"` and unlisted models.
- **R4 — Update plugin Go unit tests (`plugins/gemini-decisions/tests/`)**:
  - `test_gemini_decisions_protocol_test.go`: switch to 1-arg `TranslateSystemOneRequest(body)`, remove the `resolved` column, unreachable row `:176`, and duplicate body rows.
  - `test_gemini_decisions_service_test.go`: verify `"gemini-decision-2"` fallback, catalog override, and `nil` for `"models/gemini-decision-2"` and `"gemini-decision-3"`.
  - `test_gemini_decisions_handler_test.go`: verify native and bridged `"gemini-decision-2"` forwarding and fallback billing, plus bridged explicit Composite `model_not_found` reporting the bare public alias without leaking the upstream model.
- **R5 — Patch hygiene and scope**:
  - Format with `gofmt -w`, keep all 11 `diff --git` sections (`-U3` LF), pass `git apply --check --binary` on `v0.2.32`, and edit only `plugins/gemini-decisions/patches/` and `plugins/gemini-decisions/tests/`.

## Acceptance Criteria

- [ ] **AC1**: `cd plugins/gemini-decisions && UPSTREAM_TAG=v0.2.32 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 scripts/build.py` exits `0`, passes `go vet` and all plugin/common tests, and builds `darwin-arm64` outputs.
- [ ] **AC2**: Root `UPSTREAM_TAG=v0.2.32 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 scripts/build.py` exits `0` with zero conflict across active plugins.
- [ ] **AC3**: `TranslateSystemOneRequest(body)` forwards `"gemini-decision-2"`, `"models/gemini-decision-2"`, and unpadded non-`jev-*` models, enforces structural and `jev-*` guards, and maps `jev-*` to `"gemini-decision-1"`. Bridged explicit Composite `model_not_found` reports the bare public alias rather than the upstream model. `BillingService` falls back to `$0.10 / 1M` only for `"gemini-decision-1"` and `"gemini-decision-2"` and returns `nil` for `"models/gemini-decision-*"` and `"gemini-decision-3"`.
- [ ] **AC4**: `git -C plugins/gemini-decisions diff --check` exits `0`, all 11 patch sections remain intact with hunk-body changes confined to `gemini_decisions_handler.go`, `decisions.go`, and `billing_service.go`, `gofmt -l` is empty on edited Go tests, and no out-of-scope files change.

## Out of Scope and Accepted Limits

- **Inflight balance reservation (`patch:227`)**: Keeps `req.baseModel` because upstream `billing_inflight_reservation.go:480-498` resolves channel mapping internally.
- **Default `jev-*` target and fallback scope**: `GeminiDecisionsModel` stays `"gemini-decision-1"`, and fallback pricing covers only `"gemini-decision-1"` and `"gemini-decision-2"`.
- **Unchanged components**: Native `ResolvedUpstreamModelFromContext`, `GeminiDecisionsOwnershipModel`, `decisionsBridgeRestriction`, `resolveDecisionsUpstreamModel`, `narrowCompositeDecisionForSystemOne`, `billingModelForRestriction` dedup, `models/` helper consolidation, shared build kit, other submodules, CI workflows, and `.trellis/spec/`.
- **Live Google API calls**: Excluded and verified via unit/handler suites and full `scripts/build.py` compilation.
