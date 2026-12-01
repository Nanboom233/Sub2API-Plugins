# Final Read-Only Recheck (DeepSeek): B1-C-P, NATIVE, and the Full Gate

Independent verification. I did not read `research/bridge-recheck3-gpt.md`. Every claim below comes from the patch, the pristine scheduler, the rework-2 specification, and a controlled test run on pristine `v0.2.26`.

## 1. Verdict

**PASS.**

- B1-C-P is fixed: the bridge restriction receives the `models/`-stripped requested billing model, `selectionModel` stays raw, and `OriginalModel` plus `ChannelMappedModel` are both stripped for usage.
- NATIVE is fixed: `ForwardDecisions` calls `resolveDecisionsUpstreamModel` only when the bridge restriction context is present; native `/v1beta/decisions` keeps the explicit `account.GetMappedModel` target, including an explicit `jev-latest` target.
- The two new test groups are substantive, and the unfiltered five-package gate, `go vet`, TypeSafe, and SystemOne regressions all pass.
- No blocking bug found.

## 2. Blocking Bugs

**None.**

The previous recheck's requested-source prefix misalignment is closed:

- `requestedBillingModel := req.clientModel` (`patch:187`; applied `handler/gemini_decisions_handler.go:156`).
- For `req.systemOne`, it becomes `strings.TrimPrefix(clientRequestedModel(c, req.clientModel), "models/")` (`patch:194`; applied `:163`).
- `WithDecisionsBridgeRestriction` receives that stripped model (`patch:196`; applied `:165`).
- `selectionModel = publicModel` stays raw for the ownership/claim lookup (`patch:189-190`; applied `:159`).
- Usage strips both `OriginalModel` and `ChannelMappedModel` (`patch:359-360`; applied `:328-329`), so the `requested` and `channel_mapped`-without-mapping restrictions match the billed model.

## 3. Remaining Redundancy / Bloat

**None material.**

- One three-line defensive fallback remains in the native path: `if upstreamModel == "" { upstreamModel = model }` (`patch:1159-1161`; applied `service/gemini_decisions_service.go:85-87`). `Account.GetMappedModel` returns the input when no mapping exists, and the handler validates a non-empty model, so it is unreachable in practice. Harmless; the NATIVE fix's explicit isolation is the important part.
- Exact `wc -l` of the 10 patched files:

| File | Lines |
| --- | ---: |
| `handler/endpoint.go` | 371 |
| `handler/gemini_decisions_handler.go` | 408 |
| `pkg/geminidecisions/decisions.go` | 452 |
| `securityaudit/prompt_snapshot.go` | 761 |
| `server/routes/gateway.go` | 730 |
| `server/routes/prompt_audit_route_coverage_test.go` | 147 |
| `service/billing_service.go` | 2685 |
| `service/content_moderation_input.go` | 418 |
| `service/gateway_forward.go` | 1124 |
| `service/gemini_decisions_service.go` | 283 |

- The B1-C-P fix adds four handler lines (`requestedBillingModel` + one usage strip); the NATIVE fix adds the `isBridge` branch and keeps the native mapping path. No new parser, loop, schema, or duplicated scheduling core.
- The `upstream` source still checks the forwarded model while `RecordUsage` bills `result.Model`; the B1-C custom-claim case expects cost `0.10` with a `custom-decision-1` channel card. This is the rework-2 specification's `upstream` definition (`worker-task-bridge-rework2-glm.md:73`), not a new redundancy. If "billed model" is intended literally for all four sources, that remains a documented contract difference; the requested-source bug is fixed.

## 4. Verified Evidence

### Composition

- Patch: 10 files, 1,357 lines. On a fresh pristine `9494105c7e350937a61bd78b3f913a5a10867f58` extraction, `git apply --binary --check --whitespace=error-all` → exit `0`; apply succeeded. `gofmt -l` on the 10 patched Go files and the five plugin test files → empty.
- Overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension`: **0** across all 10 files.
- No diffs to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, or `service/account_test_service_typesafe.go`; the patch's file list contains none of them.
- No `time.Sleep` in the five plugin test files; all declare `//go:build unit` and the matching `// sub2api-package:` header.

### Full gate

```text
go test -mod=readonly -tags=unit -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit
EXIT: 0
ok  .../internal/pkg/geminidecisions  1.307s
ok  .../internal/service             269.958s
ok  .../internal/handler              70.958s
ok  .../internal/server/routes        15.275s
ok  .../internal/securityaudit         4.565s
```

- `go vet -mod=readonly -tags=unit` on all five packages → exit `0`.
- TypeSafe: `go test -tags=unit ./internal/pkg/typesafe` → `ok`, exit `0`.
- SystemOne: `go test -tags=unit -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes` → all `ok`, exit `0`.
- Targeted new tests: `-run '^(TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel|TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget)$' ./internal/handler ./internal/service` → both `ok`, exit `0`.

### B1-C-P

- `TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel` (`test_gemini_decisions_handler_test.go:1009-1060`) runs both scheduler modes and six subtests:
  - `requested` with a prefixed public model `models/gemini-decision-1`, claim `models/gemini-decision-1 → custom-decision-1`, channel prices only `gemini-decision-1`: HTTP 200, upstream `custom-decision-1`, cost `2.0`, `UsageLog.Model = gemini-decision-1`, `RequestedModel = gemini-decision-1`, `UpstreamModel = custom-decision-1`.
  - `requested` with channel prices only `models/gemini-decision-1`: rejected (404/503), no upstream call, no usage. This proves the restriction checks the bare billed model, not the raw prefixed key.
  - `channel_mapped` without a mapping, channel prices only `gemini-decision-1`: HTTP 200, cost `2.0`; the stripped `ChannelMappedModel` matches the bare price.
- The production resolver and real scheduler are used; `selectionModel` remains the raw prefixed ownership key, so the account claim still selects the account while the billed/restricted model is bare.

### NATIVE

- `ForwardDecisions` (`service/gemini_decisions_service.go:78-92`) now computes the native target first: `strings.TrimPrefix(strings.TrimSpace(account.GetMappedModel(model)), "models/")`, falls back to `model` only if empty, and calls `resolveDecisionsUpstreamModel` **only** inside `if bridge, isBridge := decisionsBridgeRestrictionFromContext(ctx); isBridge`.
- `TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget` (`test_gemini_decisions_service_test.go:475-486`) sets `model_mapping = {"gemini-decision-1": "jev-latest"}`, calls `ForwardDecisions` without a bridge restriction, and asserts the sent body model is `jev-latest` and `result.UpstreamModel == "jev-latest"`. This proves the native route preserves the explicit account mapping target instead of applying the bridge's `jev-latest` guard.
- The bridge path still applies `resolveDecisionsUpstreamModel`, the final `jev-latest` guard, and the channel-wins-over-claim gate. The B1-P/B1-C suites from the previous rework remain green in the unfiltered run.

### Previous residual edges

1. `jev-latest` never reaches Google on the bridge: the final guard in `resolveDecisionsUpstreamModel` remains (`service/gemini_decisions_service.go` final block); the bridge tests send `gemini-decision-1` for identity claims.
2. Channel mapping wins over the account claim unless the account explicitly maps the channel-mapped model: the `!channelMapped` gate remains; the channel_mapped test sends `channel-decision-1` and bills it.

## Cleanup

The temporary tree `/tmp/sub2api-v026-recheck3-ds` is moved to Trash before the callback. Only this report is written in the repository.
