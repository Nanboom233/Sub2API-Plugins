# Implementation Report: `POST /v1/systemone` to Gemini Decisions Bridge

Worker: GLM-5.4 max. Date: 2026-12-01, time zone +0800.
Tasks: `research/worker-task-bridge-impl-glm.md`, `research/worker-task-bridge-rework-glm.md`, `research/worker-task-bridge-rework2-glm.md`, and `research/worker-task-bridge-rework3-glm.md`. Base: pristine Sub2API `v0.2.26`, commit `9494105c7e350937a61bd78b3f913a5a10867f58` (`git rev-parse HEAD` returned this value for every clone).
No commit, push, or remote repository was made. `.vscode/`, the root `README.md`, and `.trellis/spec/` are unchanged. Their modification times are 2026-11-09 and 2026-11-29. `account_test_service_typesafe.go` is unchanged.

## 1. Change boundary

Files changed in the repository:

| File | Change |
| --- | --- |
| `plugins/gemini-decisions/patches/gemini-decisions.patch` | Replaced with the new export |
| `plugins/gemini-decisions/tests/test_gemini_decisions_protocol_test.go` | Extended |
| `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go` | Extended |
| `plugins/gemini-decisions/tests/test_gemini_decisions_routes_test.go` | Extended |
| `plugins/gemini-decisions/tests/test_gemini_decisions_service_test.go` | Extended in rework 3 |
| `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report-bridge.md` | This report |

The prompt-audit suite is unchanged. Build outputs are published under `dist/build/` of the root and of the plugin.

## 2. Rework 3 results

### B1-C-P: the billed requested model kept the `models/` prefix

Root cause: the Composite public model `models/gemini-decision-1` reached the bridge restriction context and `ChannelUsageFields` without the `models/` removal. The channel price list holds bare names.

Fix in `gemini_decisions_handler.go`:

- The selection key stays raw, so B1-P is intact.
- `requestedBillingModel` removes `models/` once from the client-requested model. It feeds the bridge restriction context and `clientRequestedUsageFields`.
- Usage submission also removes `models/` from `ChannelUsageFields.ChannelMappedModel`. The `requested` source and an unmapped `channel_mapped` source now restrict and bill the same bare model.

Evidence: `TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel` passes 6 subtests, 3 cases in both scheduler modes. The account mapping is `{"models/gemini-decision-1": "custom-decision-1"}` and the request model is `models/gemini-decision-1`.

| Billing source | Channel prices only | Result |
| --- | --- | --- |
| `requested` | `gemini-decision-1` | HTTP 200, upstream `custom-decision-1`, cost 2.0 at the channel price |
| `requested` | `models/gemini-decision-1` | rejected, no upstream call |
| `channel_mapped`, no channel mapping | `gemini-decision-1` | HTTP 200, upstream `custom-decision-1`, cost 2.0 at the channel price |

Negative check: without the two `models/` removals, the same 6 subtests fail.

### NATIVE: the bridge alias guard leaked into native `/v1beta/decisions`

Root cause: `ForwardDecisions` always ran `resolveDecisionsUpstreamModel`. Its TypeSafe alias guard replaced an explicit native account mapping target such as `{"gemini-decision-1": "jev-latest"}`.

Fix in `gemini_decisions_service.go`: `ForwardDecisions` keeps the native direct mapping verbatim. It calls `resolveDecisionsUpstreamModel` only when the bridge restriction context is present.

Evidence: `TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget` passes. Without the guard, the outbound JSON carries `gemini-decision-1` instead of the account mapping target.

## 3. Rework 2 results

### B1-P: the bridge stripped `models/` from the public ownership key

Root cause, verified in pristine source:

- `service/gateway_service.go:1672` matches the raw public key of `model_mapping`.
- `service/composite_route_resolver.go:155-163` and `service/account.go:1006` use the same raw key.
- `RequestedPublicModelFromContext` (`service/composite_platform.go:78-88`) trims whitespace and returns `ok` only for a non-blank value.

Fix:

- `GeminiDecisionsOwnershipModel` in `gemini_decisions_service.go` returns the raw public model. The duplicate `systemOneOwnershipModel` in the handler is gone.
- `serveDecisions` selects with that raw key.
- `resolveDecisionsUpstreamModel` looks up the raw key and strips `models/` only from the mapping target.

Evidence: `TestGeminiDecisionsSystemOneBridgeKeepsThePrefixedOwnershipKey` passes 6 subtests, 3 claims in both scheduler modes. The request model is `models/gemini-decision-1`. `UsageLog.Model` and `UsageLog.RequestedModel` are `gemini-decision-1`.

| Account mapping | Upstream model | `UsageLog.UpstreamModel` |
| --- | --- | --- |
| `{"models/gemini-decision-1": "custom-decision-1"}` | `custom-decision-1` | `custom-decision-1` |
| `{"models/gemini-decision-1": "models/custom-decision-1"}` | `custom-decision-1` | `custom-decision-1` |
| `{"models/gemini-decision-1": "models/gemini-decision-1"}` | `gemini-decision-1` | `gemini-decision-1` |

Negative check: with the prefix stripped again, the same 6 subtests fail.

### B1-C: channel pricing restrictions checked the selection key, not the billed model

Root cause, verified in pristine source:

- `gateway_scheduling.go:124` and `:71` call `checkChannelPricingRestriction` with the selection key.
- `gateway_forward.go:988-993` resolves the channel mapping on that key.
- `gateway_forward.go:1017-1026` checks the upstream source per account with `resolveAccountUpstreamModel`.
- `load_batch=true` reaches the per-account check through `isChannelRestricted` at `gateway_scheduling.go:248-251`. `load_batch=false` reaches it at `:2119` and `:2386`.

Fix:

- `WithDecisionsBridgeRestriction` stores the requested model, the effective model, and the channel mapping. `serveDecisions` sets it for bridge requests only. The same context reaches `ForwardDecisions`, so its exported signature is unchanged.
- `checkChannelPricingRestriction` and `isUpstreamModelRestrictedByChannel` in `gateway_forward.go` each get one 3-line hook. The hook is active only when the bridge context is present. Native requests take the unmodified path.
- `resolveDecisionsRestrictionModel` returns the model that `RecordUsage` bills:

| Billing source | Restricted model |
| --- | --- |
| `requested` | the requested model |
| `channel_mapped` | the mapped model, else the requested model |
| `response_model` and other sources | the effective model |
| `upstream` | none here. `resolveDecisionsUpstreamModel` runs per account. |

- `resolveDecisionsUpstreamModel` serves `ForwardDecisions` and the upstream restriction check. A direct account mapping wins. A channel mapping wins over an account claim. `jev-latest` never reaches Google.

Evidence: `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel` passes 18 subtests, 9 cases in both scheduler modes. It uses the production ownership resolver, the real scheduler, and a channel with `RestrictModels = true`.

| Case | Channel prices only | Result |
| --- | --- | --- |
| `channel_mapped`, mapping `gemini-decision-1 -> channel-decision-1` | `channel-decision-1` | HTTP 200, upstream `channel-decision-1`, cost 4.0 |
| `channel_mapped`, no mapping | `jev-latest` | HTTP 200, upstream `gemini-decision-1`, cost 2.0 |
| `channel_mapped`, no mapping | `gemini-decision-1` | rejected, no upstream call |
| `response_model`, same mapping | `channel-decision-1` | HTTP 200, upstream `channel-decision-1`, cost 4.0 |
| `upstream`, identity claim `{"jev-latest": "jev-latest"}` | `gemini-decision-1` | HTTP 200, upstream `gemini-decision-1` |
| `upstream`, identity claim | `jev-latest` | rejected, no upstream call |
| `upstream`, claim `{"jev-latest": "custom-decision-1"}` | `custom-decision-1` | HTTP 200, upstream `custom-decision-1` |
| `requested`, pure Gemini group | `jev-latest` | HTTP 200, cost 2.0 |
| `requested`, pure Gemini group | `gemini-decision-1` | rejected, no upstream call |

A rejected Composite request gives HTTP 404 `model_not_found`. A rejected pure Gemini request gives HTTP 503.

Negative check: with both hooks disabled, 12 of the 18 subtests fail.

Unchanged key paths: `TestGeminiDecisionsSystemOneBridgeKeepsUnchangedKeyPaths` passes 4 subtests. A pure Gemini group and an explicit Composite route with the account mapping `{"gemini-decision-1": "gemini-decision-1"}` return HTTP 200 in both scheduler modes.

### Small cleanups

- `translateSystemOneQuestion` returns the wire question only. `translateSystemOneQuestions` reads its type.
- Redundant `TrimSpace`, empty, and unreachable checks are gone.

## 4. Rework 1 results

### B1: an account-owned Composite route returned 503

Root cause, verified in pristine source:

- `service/composite_platform.go:236` rebuilds a route decision with `PublicModel = requestedModel`.
- `service/gateway_scheduling.go:2631-2634` rejects an account of an account-owned route unless it claims that exact model.
- The bridge selected accounts with the canonical model `gemini-decision-1`. The account claimed `jev-latest`. Both scheduler modes rejected it.

Fix: `serveDecisions` keeps a separate selection model. `ForwardDecisions` uses the account claim of the public model.

Evidence: `TestGeminiDecisionsSystemOneBridgeServesAccountOwnedCompositeRoute` passes 6 subtests, 3 claims in both scheduler modes. With the selection branch disabled, the same 6 subtests fail.

### B2: the prompt-audit route coverage test failed on the unfiltered run

The patch updates the existing upstream fixture `backend/internal/server/routes/prompt_audit_route_coverage_test.go`. It adds `/decisions` with `gemini_decisions_handler.go`, and adds that file to `/systemone`. This follows `.trellis/spec/backend/directory-structure.md:85`.

### Redundancy cuts and robustness

| Item | Result |
| --- | --- |
| Sorting | `slices.Sorted(maps.Keys(...))`. The `sort` import is gone. |
| Wire questions | `systemOneWireQuestion` struct with raw `Instructions` and `Criteria`. |
| Question errors | `question %q: %w` is wrapped once. |
| N1 | Only requested answers are projected. Upstream extra answer keys are dropped. |
| N2 | `ErrDecisionsPromptBlocked` needs a non-blank `block_reason`. |
| Handler | The unused `reqLog` parameter of `serveDecisions` is gone. |

Not changed, as the tasks require: `content_moderation.go`, the per-question answer decode, and the two entry preambles.

## 5. Production changes

The patch has 10 files: 9 production files and 1 existing upstream test fixture. Zero new plugin test files are in the patch.

| Patch file | Before the bridge | After the bridge | After rework 1 | After rework 2 | After rework 3 |
| --- | --- | --- | --- | --- | --- |
| `backend/internal/pkg/geminidecisions/decisions.go` | 100 | 432 | 429 | 429 | 429 |
| `backend/internal/handler/gemini_decisions_handler.go` | 236 | 379 | 400 | 390 | 394 |
| `backend/internal/service/gemini_decisions_service.go` | 183 | 188 | 220 | 265 | 267 |
| `backend/internal/service/gateway_forward.go` | 0 | 0 | 0 | 7 | 7 |
| `backend/internal/server/routes/gateway.go` | 13 | 20 | 20 | 20 | 20 |
| `backend/internal/handler/endpoint.go` | 5 | 5 | 6 | 6 | 6 |
| `backend/internal/server/routes/prompt_audit_route_coverage_test.go` | 0 | 0 | 2 | 2 | 2 |
| `billing_service.go`, `content_moderation_input.go`, `prompt_snapshot.go` | unchanged | unchanged | unchanged | unchanged | unchanged |
| Patch total | 689 lines, 25,801 bytes | 1,210 lines, 47,573 bytes | 1,286 lines, 51,697 bytes | 1,351 lines, 55,117 bytes | 1,357 lines, 55,499 bytes |

The rework 3 patch has 1,200 insertions and 2 deletions against pristine. The numbers are `wc -l` and `wc -c` results.

Contracts kept:

- `TranslateSystemOneRequest` decodes exact-key `map[string]json.RawMessage` with `json.Unmarshal`. It has no duplicate-key walker.
- `serveDecisions` takes a plain `decisionsRequest` struct.
- `/v1beta/decisions` keeps its Google error types and its loop contract.
- `ForwardDecisions` keeps its exported signature.
- `handler/gateway_systemone.go`, `service/gateway_systemone.go`, and `pkg/typesafe/*` have no edit.

## 6. Tests

| Suite | Lines before the bridge | After rework 1 | After rework 2 | After rework 3 | Top-level before the bridge | After rework 1 | After rework 2 | After rework 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `test_gemini_decisions_protocol_test.go` | 110 | 369 | 369 | 369 | 5 | 9 | 9 | 9 |
| `test_gemini_decisions_handler_test.go` | 381 | 858 | 1,065 | 1,110 | 12 | 24 | 27 | 28 |
| `test_gemini_decisions_routes_test.go` | 170 | 456 | 456 | 456 | 3 | 9 | 9 | 9 |
| `test_gemini_decisions_service_test.go` | 473 | 473 | 473 | 486 | 14 | 14 | 14 | 15 |
| `test_gemini_decisions_prompt_audit_test.go` | 52 | 52 | 52 | 52 | 2 | 2 | 2 | 2 |
| Total | 1,186 | 2,208 | 2,415 | 2,473 | 36 | 58 | 61 | 63 |

Result on the exported patch: 63 top-level tests and 227 subtests pass. 0 fail. After rework 2: 61 top-level tests and 221 subtests. After rework 1: 58 top-level tests and 193 subtests.

## 7. Verification gates

| Gate | Command | Result |
| --- | --- | --- |
| Standalone patch check | `git apply --binary --check` on pristine `9494105c` | OK |
| Standalone whitespace | apply, then `git diff --cached --check` | exit 0, 10 files, 1,200 insertions |
| Four-plugin apply | check and apply for `codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension` in lexical order | all applied, `git diff --cached --check` exit 0 |
| File overlap | patch `diff --git` headers against the other three plugins | 0, 0, 0 |
| Patch hygiene | CR count, trailing whitespace, plugin test file count | 0, 0, 0 |
| gofmt | `gofmt -l` on 10 patched Go files and 5 suites | empty |
| Unfiltered five-package tests | `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` | exit 0 |
| vet | `go vet -mod=readonly -tags=unit` on the five packages | exit 0 |
| TypeSafe regression | `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/typesafe` | ok |
| System One regression | `go test -mod=readonly -tags=unit -count=1 -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes` | exit 0, 3 ok |

Unfiltered five-package output:

```text
ok  github.com/Wei-Shaw/sub2api/internal/pkg/geminidecisions  1.592s
ok  github.com/Wei-Shaw/sub2api/internal/service             267.878s
ok  github.com/Wei-Shaw/sub2api/internal/handler              66.821s
ok  github.com/Wei-Shaw/sub2api/internal/server/routes        11.434s
ok  github.com/Wei-Shaw/sub2api/internal/securityaudit         1.134s
```

## 8. Builds

The builds ran one after the other.

| Build | Command | Exit | Wall time | Finished | Binaries |
| --- | --- | --- | --- | --- | --- |
| Standalone | `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in `plugins/gemini-decisions` | 0 | 322 s | 07:14:49 | 10, modified 07:14:42 to 07:14:43 |
| Combined | `python3 -B scripts/build.py` in root | 0 | 466 s | 07:22:39 | 10, modified 07:22:27 to 07:22:29 |

- Latest edit under `plugins/gemini-decisions/`: 07:03:15 (`patches/gemini-decisions.patch`). All 20 binaries are newer.
- Darwin arm64 `-version` prints `Sub2API 0.2.26` for both builds.
- The standalone log shows 9 `ok` suite lines. The combined log shows 18 `ok` suite lines. Neither log has a `FAIL` line.

## 9. Cleanup

Moved to `~/.Trash/`: the clones `sub2api-v026-rework3-20261201`, `sub2api-v026-rework3-verify-20261201`, and `sub2api-v026-rework3-combined-20261201`, the previous export `gemini-decisions.patch.pre-rework3-20261201`, and the helper script, logs, and test count with a `-20261201` suffix. The earlier rounds moved their clones and exports in the same way. No build workspace remains in the temporary directory.

## 10. Observations for the coordinator

- Billing follows the actual group source. With channel source `requested`, or `channel_mapped` without a mapping, a `jev-latest` client request costs the `jev-latest` fallback price of $0.042 per 1M. `UsageLog.Model` still records `gemini-decision-1`. The channel restriction uses the same model.
- Exhaustion without a passthrough rule returns the native mapping. Upstream 429 gives HTTP 429 `rate_limit_error`, not a fixed 502.
- A `prompt_feedback` object with answers is dropped from the projected response.
- The route dispatch test uses a probe body that both handlers reject with a different message. Mixed Composite cases use the production ownership resolver.
- `.trellis/spec/backend/gemini-decisions.md` does not describe the bridge yet. All four tasks kept `.trellis/spec/` untouched.
