# Post-Rework-2 Read-Only Recheck (DeepSeek): B1-P, B1-C, Residual Edges, and Gates

Independent verification. I did not read `research/bridge-recheck2-gpt.md`; I read `implementation-report-bridge.md` only for context and verified every claim against the patch, the pristine scheduler, the rework-2 specification, and a controlled test run.

## 1. Verdict

**BLOCKED.**

- B2, B1-P, the two previous residual edges, and the main B1-C matrix all pass.
- One B1-C alignment bug remains: for a **prefixed public ownership key** (`models/...`), the `requested` restriction checks the raw prefixed model while `RecordUsage` bills the `models/`-stripped `OriginalModel`. A Composite account-owned route with a `BillingModelSource=requested` restricted channel therefore rejects a model that billing would price, or admits one that billing cannot price. The rework-2 specification explicitly requires the bare requested model matching `channelUsageFields.OriginalModel`.
- All five unfiltered packages, `go vet`, TypeSafe, and SystemOne regressions are green; this is a static correctness gap in an untested cross-product, not a test failure.

## 2. Blocking Bugs

### B1-C requested-source prefix misalignment

Exact path:

1. `serveDecisions` stores the bridge restriction with `clientRequestedModel(c, req.clientModel)` (`patch:191-194`; applied `handler/gemini_decisions_handler.go:161-162`). `clientRequestedModel` returns `RequestedPublicModel` when present (`handler/content_moderation_helper.go:26-35`), and `WithCompositeRouteDecision` stores that public model **raw** (`service/composite_platform.go:45-47`). The B1-P test confirms `decision.PublicModel == "models/gemini-decision-1"` (`test_gemini_decisions_handler_test.go:866-895`).
2. `resolveDecisionsRestrictionModel` for `BillingModelSourceRequested` returns `bridge.requestedModel` unchanged (`patch:1337-1340`; applied `service/gemini_decisions_service.go:267-270`). The hook passes it to `IsModelRestricted` (`gateway_forward.go:991-992`).
3. `RecordUsage` for the requested source uses `fields.OriginalModel` (pristine `service/gateway_usage_billing.go:933-935`), and the handler strips `models/` from `OriginalModel` at `patch:356` / applied `handler/gemini_decisions_handler.go:325`.

Consequence: with public model `models/gemini-decision-1`, a restricted channel that prices only the billed bare `gemini-decision-1` checks the raw `models/gemini-decision-1`, does not find it, and rejects the request (404/503, no upstream call) even though billing would use `gemini-decision-1`. Pricing only the prefixed name admits the request but bills the bare model/fallback. The spec is explicit: `worker-task-bridge-rework2-glm.md:66` stores `requestedModel = bare client model`, and `:70` requires the requested restriction to match `channelUsageFields.OriginalModel`.

Test gap: the B1-P test uses a prefixed public model but no channel (`:866-895`); the B1-C requested cases use a pure Gemini group with a bare model (`:896-...`). No test combines a prefixed public model with a requested-source restricted channel, so the green matrix does not cover the bug.

Minimal fix:

- Normalize the billed requested model once, e.g. `requestedModel := strings.TrimPrefix(clientRequestedModel(c, req.clientModel), "models/")`, and pass that to `WithDecisionsBridgeRestriction`.
- Also strip `models/` from `channelUsageFields.ChannelMappedModel` for the no-mapping `channel_mapped` branch, so that source keeps matching its billed model.
- Add a B1-P × B1-C test: Composite account-owned public `models/gemini-decision-1`, `BillingModelSource=requested`, `RestrictModels=true`, channel prices only `gemini-decision-1` → 200 and cost at the bare model; the reverse pricing must be defined.

Related, non-blocking: the `channel_mapped` no-mapping branch returns the same raw `bridge.requestedModel` (`patch:1343-1347`). It currently matches the raw `ChannelMappedModel` (the handler does not strip that field), but the spec's bare intent and a bare channel price list can still reject or misprice a prefixed public model. The normalization above closes both.

## 3. Remaining Redundancy / Bloat

**None material.**

- Exact `wc -l` of the 10 patched files:

| File | Lines |
| --- | ---: |
| `handler/endpoint.go` | 371 |
| `handler/gemini_decisions_handler.go` | 404 |
| `pkg/geminidecisions/decisions.go` | 452 |
| `securityaudit/prompt_snapshot.go` | 761 |
| `server/routes/gateway.go` | 730 |
| `server/routes/prompt_audit_route_coverage_test.go` | 147 |
| `service/billing_service.go` | 2685 |
| `service/content_moderation_input.go` | 418 |
| `service/gateway_forward.go` | 1124 |
| `service/gemini_decisions_service.go` | 281 |

- The rework-2 cleanup is applied: `translateSystemOneQuestion` now returns only `(systemOneWireQuestion, error)` (`decisions.go:255`), and `translateSystemOneQuestions` reads `question.Type` (`decisions.go:249`). The duplicate `systemOneOwnershipModel` is gone; the handler dropped from 415 to 404 lines. The `reqLog` parameter remains out of `serveDecisions`. The dead `if upstreamModel == ""` duplication is gone; the final guard is the single `patch:1325-1330` block.
- The `gateway_forward.go` seam is 4 + 3 added lines (`patch:1048-1051`, `1059-1061`); both hooks are context-gated. No new parser, loop, or duplicate schema.
- The service grew from 230 to 281 lines for the restriction context and the three shared resolvers; the handler shrank. This is required B1-C/B1-P plumbing, not bloat.

## 4. Verified Evidence

### Composition and gates

- Patch: 10 files, 1,351 lines. `git apply --binary --check --whitespace=error-all` on a fresh pristine `v0.2.26` extraction → exit `0`; apply succeeded. `gofmt -l` on the 10 patched Go files and the five plugin test files → empty; targeted trailing-whitespace scan → empty.
- Overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension`: **0** across all 10 files. `gateway_forward.go` is not touched by any other plugin.
- No diffs to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, or `service/account_test_service_typesafe.go`. The `gateway_systemone.go` text in the patch is only the prompt-audit fixture's `"/systemone"` map entry; the `typesafe` text is the service import of `typesafe.JevLatestModel`.
- **UNFILTERED** five-package gate:

```text
go test -mod=readonly -tags=unit -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit
EXIT: 0
ok  .../internal/pkg/geminidecisions  3.062s
ok  .../internal/service             265.247s
ok  .../internal/handler              66.870s
ok  .../internal/server/routes        11.479s
ok  .../internal/securityaudit         0.981s
```

- `go vet -mod=readonly -tags=unit` on all five packages → exit `0`.
- TypeSafe: `go test -tags=unit ./internal/pkg/typesafe` → `ok`, exit `0`.
- SystemOne: `go test -tags=unit -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes` → all `ok`, exit `0`.

### B1-P: prefixed public ownership key

- `GeminiDecisionsOwnershipModel` returns the raw public model, with no `models/` strip (`patch:1299-1308`; applied `service/gemini_decisions_service.go:232-239`). `selectionModel` uses it raw for `req.systemOne` (`patch:186-190`). The scheduler's `explicitModelMappingClaims` therefore matches the raw account mapping key (`gateway_scheduling.go:2630-2636`, pristine `explicitModelMappingClaims` at `gateway_service.go:1668-1673`).
- `resolveDecisionsUpstreamModel` looks up the claim with the raw public key and strips `models/` only on the returned target (`patch:1310-1322`). The final guard replaces any `jev-latest` with `effectiveModel` or `gemini-decision-1` (`patch:1325-1330`).
- `TestGeminiDecisionsSystemOneBridgeKeepsThePrefixedOwnershipKey` (`test_gemini_decisions_handler_test.go:866-895`) runs both scheduler modes with claims `custom-decision-1`, `models/custom-decision-1`, and `models/gemini-decision-1`; it asserts `decision.PublicModel == "models/gemini-decision-1"`, HTTP 200, the exact upstream/response model, one call, cost, and `UsageLog.Model`/`RequestedModel`/`UpstreamModel`. Strong.

### B1-C: 4-source matrix and hooks

- Hooks: `checkChannelPricingRestriction` (`gateway_forward.go:991-992`) and `isUpstreamModelRestrictedByChannel` (`gateway_forward.go:1026-1027`). `resolveDecisionsRestrictionModel` maps requested → requested model, upstream → `""` (per-account hook), channel_mapped → mapped/requested, default/response_model → effective (`patch:1334-1351`). `resolveDecisionsUpstreamModel` is shared by `ForwardDecisions` and the upstream hook (`patch:1147-1167`, `1310-1332`).
- `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel` (`test_gemini_decisions_handler_test.go:896-971`) covers both scheduler modes and 9 cases: channel_mapped mapped/unmapped-admit/unmapped-reject, response_model mapped, upstream identity admit/reject, upstream custom, requested admit/reject. It asserts admission/rejection, no upstream/usage on rejection, the exact upstream model, and cost.
- The requested source is the blocking gap above for prefixed public models. The `upstream` source intentionally checks the forwarded model, not `result.Model`: the custom-claim case expects cost `0.10` while the channel card is `custom-decision-1` at `2e-6`, because `RecordUsage` under `BillingModelSourceUpstream` bills `result.Model` (`gemini-decision-1`) while the restriction checks the forwarded `custom-decision-1`. This matches the rework spec's `upstream` definition (`worker-task-bridge-rework2-glm.md:73`); it is a documented forwarding/billing divergence, not the requested-source bug. If the recheck's "billed model" wording is literal for all four sources, this is a second contract gap; the specification says otherwise.
- No non-bridge request sees the hooks: the restriction context is attached only for `req.systemOne` (`patch:191-194`). Native `/v1beta/decisions`, native `/v1/systemone`, and the standard routes take the unmodified path. The only shared-forwarder change is the final `jev-latest` guard, which is the intended safety fix.

### Previous residual edges

1. **`jev-latest` never reaches Google**: the final guard at `patch:1325-1330` replaces `upstreamModel == "" || upstreamModel == jev-latest` with `effectiveModel`, or `gemini-decision-1` when `effectiveModel` is also `jev-latest`. A channel mapping to `jev-latest` plus an identity claim now falls to `gemini-decision-1`. Closed. The B1-C upstream identity cases send `gemini-decision-1`; the `TestGeminiDecisionsSystemOneBridgeKeepsUnchangedKeyPaths` pure/explicit identity cases send `gemini-decision-1`.
2. **Channel mapping wins over the account claim**: the claim branch is gated by `!channelMapped` (`patch:1318`). The channel_mapped test with `gemini-decision-1 → channel-decision-1` sends `channel-decision-1`, not the claim target; closed. The direct account mapping of the channel-mapped model still wins first (`patch:1316-1317`), as required. No test explicitly maps the channel-mapped model, but the code path is clear.

### New tests and hygiene

- The three new handler tests (`:866`, `:896`, `:973`) use the production ownership resolver, the real scheduler, and a synthetic upstream. They assert HTTP status, exact upstream/response model, cost, call counts, and usage fields; no sleeps, no `NotEqual` shortcuts. The B1-P and B1-C matrices run both `load_batch=false` and `true`.
- All five test files declare `//go:build unit` and the matching `// sub2api-package:` header; the patch contains no new plugin test file (only the existing upstream prompt-audit fixture's 2-line update).
- The B1-C requested prefix cross-product is the missing test that would expose the blocking bug.

## Cleanup

The temporary tree `/tmp/sub2api-v026-recheck2-ds` is moved to Trash before the callback. Only this report is written in the repository.
