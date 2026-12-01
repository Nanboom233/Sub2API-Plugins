# Implementation Plan: Gemini Decisions API Plugin

References: [prd.md](prd.md), [design.md](design.md).
Pristine base: Sub2API `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`. Unauthenticated Git only; no remote repo creation, commit, or push.

## 1. Scaffold `plugins/gemini-decisions` Submodule (R1)

- [x] Copy aligned build-kit files from `plugins/sub2api-plugin-template` into `plugins/gemini-decisions`: `.github/workflows/build.yml`, `.gitignore`, `LICENSE`, `licenses/`, `scripts/`, and `tests/{support.py,test_build.py,test_installer_test.go}`. Omit `README.md`.
- [x] Initialize `plugins/gemini-decisions` as a local Git repo on `main`, set `origin` to `https://github.com/Nanboom233/sub2api-gemini-decisions` (no push), and register `[submodule "plugins/gemini-decisions"]` in root `.gitmodules`.
- [x] Verify all 13 shared build-kit files (including `build.yml`) have identical SHA-256 across root and all 5 submodules.

## 2. Implement & Export `patches/gemini-decisions.patch` (R2–R7)

- [x] In a pristine temporary `v0.2.26` tree outside the repo, implement:
  - `backend/internal/pkg/geminidecisions/decisions.go` (`ExtractModel`, `RewriteModel`, `ParseUsage`, `ExtractText`).
  - `backend/internal/service/gemini_decisions_service.go` (`IsGeminiDecisionsAccount`, `GeminiDecisionsExclusions`, `ForwardDecisions`).
  - `backend/internal/handler/gemini_decisions_handler.go` (`GeminiV1BetaDecisions` + mandatory usage recording).
  - Minimal seams in `backend/internal/server/routes/gateway.go`, `backend/internal/handler/endpoint.go`, `backend/internal/service/billing_service.go`, `backend/internal/service/content_moderation_input.go`, and `backend/internal/securityaudit/prompt_snapshot.go`.
- [x] Export `plugins/gemini-decisions/patches/gemini-decisions.patch` with zero new plugin test files included (existing upstream contract fixtures updated in step 6 per `directory-structure.md:85`).
- [x] Verify `git apply --binary --check` and `git diff --check` standalone on pristine `v0.2.26`, AND verify combined lexical application (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`) with zero rejected hunks and zero touched files shared with existing plugins.

## 3. Add Flat Native Go Business Tests (R8)

- [x] Under `plugins/gemini-decisions/tests/` (flat, with `// sub2api-package:` headers), add:
  - `test_gemini_decisions_protocol_test.go` (`backend/internal/pkg/geminidecisions`): model extract/normalize/rewrite, invalid JSON/blank model, snake_case `usage` decode, multimodal text extraction skipping base64/URIs.
  - `test_gemini_decisions_service_test.go` (`backend/internal/service`): eligibility & exclusions (Vertex Express `serviceaccount`, Vertex SA, OAuth/Code Assist, Antigravity excluded), `ForwardDecisions` (URL, headers, mapping rewrite, raw 2xx passthrough, 400/413/422 non-failover, 5xx/429 single-attempt failover, client-cancel handling, unreadable/oversized 2xx non-replay), `BillingService` `$0.10/1M` fallback & override precedence, `content_moderation_input` extraction.
  - `test_gemini_decisions_handler_test.go` (`backend/internal/handler`): full HTTP `GeminiV1BetaDecisions` flow (wrong platform, invalid body 400, skipping 10 ineligible accounts without exhausting switches, failover, non-replay on malformed 2xx, mandatory `RecordUsage` with `/v1beta/decisions` endpoint and cost).
  - `test_gemini_decisions_routes_test.go` (`backend/internal/server/routes`) + `test_gemini_decisions_prompt_audit_test.go` (`backend/internal/securityaudit`): `/v1beta/decisions` registration, body-model allowlist & Composite resolution with body restoration, and prompt-audit snapshot extraction.
- [x] Run `gofmt -d` and focused `go test -tags=unit` + `go vet -tags=unit` across all affected packages in the temporary tree.

## 4. Build Verification Gates (AC6)

- [x] Run standalone build in `plugins/gemini-decisions`: `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py`. Expect exit `0`, all new + common suites passing, 10 binaries built, Darwin `arm64` `-version` = `0.2.26`.
- [x] Run argument-free combined build in root: `python3 -B scripts/build.py`. Expect exit `0`, auto-selection of `v0.2.26`, all 4 active plugins + common suites passing, 10 binaries published under `dist/build/`, Darwin `arm64` `-version` = `0.2.26`.
- [x] Clean up all temporary trees and caches; verify `.vscode/` is untouched.

## 5. Review & Spec Sync (Phase 3)

- [x] Run read-only `flash` subagent cross-check: requirements-to-code audit, anti-bloat check, zero overlap with existing plugins, build-kit SHA-256 match across all 6 repos, binary mtimes newer than edits, error order & cancellation timing.
- [x] Sync `.trellis/spec/backend/`: update `index.md` and `directory-structure.md`, and add `gemini-decisions.md` documenting executable contracts and test suites.
- [ ] Stop before any remote GitHub repo creation, `git commit`, or `git push` until explicit user approval.

## 6. Add `POST /v1/systemone` → Gemini Decisions Routing (R9, AC8)

- [x] Update `plugins/gemini-decisions/patches/gemini-decisions.patch` (10 files: 3 new + 6 production edits + 1 existing upstream `prompt_audit_route_coverage_test.go` fixture per `directory-structure.md:85`; 0 new plugin test files; 0 overlap with the other 3 plugins):
  - `backend/internal/pkg/geminidecisions/decisions.go`: root exact-key `map[string]json.RawMessage` + raw nested-field `TranslateSystemOneRequest` (`systemOneWireQuestion`, `slices.Sorted(maps.Keys(...))`, reject unknown/non-canonical keys, model admission, `state` → `input`, `noul.criteria` rename, non-blank string `instructions` & `score.criteria`, string/`""` `noul.criteria` & `choice.criteria` with `null` → `""`, `stream`/`assets` rejection) and `TranslateDecisionsResponse` (project only requested `questionTypes` IDs, drop extra answer IDs, exact-number `answers`, synthesize `"type"` if omitted upstream, `model`, `usage` from `result.Usage`, non-blank `prompt_feedback.block_reason` safety-block error, strict answer value type checks).
  - `backend/internal/service/gemini_decisions_service.go` + `backend/internal/service/gateway_forward.go`: add exported `RecordDecisionsResponseError`, `GeminiDecisionsOwnershipModel`, and `WithDecisionsBridgeRestriction`; keep native `/v1beta/decisions` `account.GetMappedModel` verbatim; scope bridge `resolveDecisionsUpstreamModel` and the two 3-line `gateway_forward.go` `RestrictModels` hooks strictly to bridged requests (aligning all four `BillingModelSource` modes across both scheduler modes).
  - `backend/internal/handler/gemini_decisions_handler.go`: extract plain-struct `serveDecisions` core (preserving explicit Google error types, raw `selectionModel` for account-owned Composite claims, bare `requestedBillingModel` for restrictions & usage, `tokenInflightEstimate(req.baseModel, req.wireBody)`, single-attempt / no-503-reset loop, nil-guarded `handleFailoverExhausted`); keep `GeminiV1BetaDecisions` on Google envelope; add `SystemOneDecisions` on Anthropic/System One envelope with `typesafe_systemone` moderation/audit, native terminal error masking, `service.MarkOpsRequestScopedError` on safety-block 400, and mandatory usage submitted before response translation on all accepted 2xx calls.
  - `backend/internal/server/routes/gateway.go` + `prompt_audit_route_coverage_test.go`: add 6-line `getGroupPlatform(c) == service.PlatformGemini` dispatch wrapper on `POST /systemone` and update the existing upstream prompt-audit route manifest for `/decisions` and `/systemone`.
  - `backend/internal/handler/endpoint.go`: extend existing Gemini branch to map `inbound == EndpointSystemOne` to `EndpointGeminiV1BetaDecisions`.
- [x] Extend flat suites under `plugins/gemini-decisions/tests/` (63 top-level tests / 227 subtests across 5 `//go:build unit` files) covering request/response translation, strict non-string/blank rejection, safety-block 400 (`block_reason`) vs empty `{}`/`null` `prompt_feedback` 502 + non-replay, extra-answer dropping, native TypeSafe forwarding 200 & ambiguous-ownership preservation, bare & `models/`-prefixed account-owned Composite claims and 4-source `RestrictModels` alignment in both `load_batch=false` & `load_batch=true`, native `/v1beta/decisions` target preservation, full-stack `RegisterGatewayRoutes` bridge 200, terminal masking & exhaustion passthrough, duplicate-key rejection, endpoint metadata, and group billing policy.
- [x] Run `gofmt -l`, unfiltered 5-package `go test -mod=readonly -tags=unit -count=1`, 5-package `go vet -mod=readonly -tags=unit`, TypeSafe & SystemOne regressions, sequential standalone + combined `v0.2.26` builds, and verify all 20 binaries are strictly newer than latest source edits.
- [x] Complete independent cross-checks across `omp` (`GLM-5.4 max` + Devin `DeepSeek V4.1 Flash max`), `codex` (`GPT-6.1-Sol high`, check-only), and read-only `flash` subagents (all PASS with zero blocking bugs and zero material redundancy), then sync `.trellis/spec/backend/` (`gemini-decisions.md`, `directory-structure.md`, `index.md`) and verify STE/spec-vs-code accuracy.

## Rollback Points

- After step 1: remove `plugins/gemini-decisions` and revert `.gitmodules`.
- After step 2–3: reset/remove `plugins/gemini-decisions/patches/` and `tests/`.
- On any combined build or review failure: return root-cause rework to the worker before syncing specs.
