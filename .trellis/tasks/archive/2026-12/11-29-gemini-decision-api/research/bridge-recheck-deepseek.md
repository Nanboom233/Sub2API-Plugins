# Post-Rework Read-Only Recheck (DeepSeek): B2, B1, Cuts, and New Tests

Independent verification. I did not read `research/bridge-recheck-gpt.md`. I read `implementation-report-bridge.md` only for context and verified every claim below against the patch, the pristine scheduler code, and a controlled test run.

## 1. Verdict

**PASS.**

- B2 is fixed: the patch updates the existing upstream prompt-audit fixture, and the **unfiltered** five-package gate exits `0`; the manifest test passes.
- B1 is fixed: the bridge selects with the public ownership key for account-owned Composite routes, and forwards the account claim target. Both scheduler modes pass with canonical, custom, and identity claims.
- The S1–S3, S7–S8, N1, N2, and `reqLog` cuts are present and clean.
- The new tests assert real behavior, with no sleeps or weak `NotEqual` shortcuts.
- No blocking bug found. Two non-blocking residual edges are noted in §4.

## 2. Blocking Bugs

**None.**

## 3. Remaining Redundancy / Bloat

**None material.**

- The exact current sizes are `decisions.go` **452 lines**, `gemini_decisions_handler.go` **415 lines**, and `gemini_decisions_service.go` **230 lines**. The task's 429/400/220 are stale estimates: the B1 `systemOneOwnershipModel` (+14 handler lines), `accountClaimedModel` (+20 service lines), the N2 `systemOnePromptBlocked` helper (~10 decisions lines), the wire struct, and the improved model error account for the difference. These are required contracts, not a second parser or loop.
- One small dead fallback remains: `if upstreamModel == "" { upstreamModel = model }` at `patch:1149-1151` is unreachable for validated non-empty models because `Account.GetMappedModel` returns the input when no mapping exists. Two or three defensive lines; harmless, not worth a rework.
- The cuts are confirmed: `sortedKeys` is gone; `ExtractText` and the translators use `slices.Sorted(maps.Keys(...))` (`decisions.go:87,92,243,304`; `patch:539,544,695,756`). The per-question map plus `json.Marshal` is replaced by `systemOneWireQuestion` (`patch:568-574`; `decisions.go:118`). The `question %q: %w` wrap exists once at `patch:698`. N1 projects only requested IDs (`patch:838-849`). N2 requires a non-blank `block_reason` (`patch:865-875`). `serveDecisions` no longer takes `reqLog` (`patch:174`); the entry handlers still use it for body-read errors and audit, which is correct.
- The handler still has ~20 lines of duplicated auth/body/request-logger preamble between the two entry points. This is unchanged, deliberate for the two error envelopes, and not a new regression.

## 4. Verified Evidence

### B2: unfiltered five-package gate and the upstream fixture

- Pristine tree: `git archive HEAD` from a verified `9494105c7e350937a61bd78b3f913a5a10867f58` clone; patch applied with `git apply --binary --check` and `git apply --binary`.
- The patch now includes `backend/internal/server/routes/prompt_audit_route_coverage_test.go` with exactly two changes (`patch:977-990`):
  - `"/systemone": {"gateway_systemone.go", "gemini_decisions_handler.go"}`.
  - `"/decisions": {"gemini_decisions_handler.go"}`.
- This is the existing-upstream-fixture exception at `.trellis/spec/backend/directory-structure.md:85` ("When a native contract changes, patch its existing upstream test fixtures as needed"). The patch contains **no new plugin test file**: the only `new file mode` entries are the three production files (`patch:27,448,1052`). File overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension` is **0**.
- `git apply --binary --check --whitespace=error-all` on a fresh pristine extraction: exit `0`. `gofmt -l` on the nine patched files and the five plugin tests: empty. A targeted trailing-whitespace scan on those files: empty. (A whole-tree `git diff --cached --check` flags pre-existing upstream whitespace in unrelated files, not this patch.)
- Unfiltered gate, exactly as required:

```text
go test -mod=readonly -tags=unit -count=1 \
  ./internal/pkg/geminidecisions ./internal/service ./internal/handler \
  ./internal/server/routes ./internal/securityaudit
EXIT: 0
ok  .../internal/pkg/geminidecisions  3.067s
ok  .../internal/service             265.568s
ok  .../internal/handler              66.972s
ok  .../internal/server/routes        11.423s
ok  .../internal/securityaudit         0.956s
```

- The formerly failing manifest test passes alone: `go test -tags=unit -run '^TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage$' ./internal/server/routes` → `ok`, exit `0`.
- `go vet -mod=readonly -tags=unit` on all five packages: exit `0`.
- TypeSafe regression: `go test -tags=unit ./internal/pkg/typesafe` → `ok`, exit `0`.
- SystemOne regressions: `go test -tags=unit -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes` → all `ok`, exit `0`.

### B1: exact Gemini ownership claim

- Pristine evidence matches the rework's root cause:
  - `backend/internal/service/gateway_scheduling.go:2630-2636` rejects an account of an account-owned Composite route unless `explicitModelMappingClaims(account, publicModel)` is true.
  - `backend/internal/service/composite_platform.go:236` rebuilds the route decision with `PublicModel: requestedModel`.
  - `backend/internal/service/gateway_service.go:1668-1673` defines the exact, nonblank claim.
- Fix in `serveDecisions`: `selectionModel := effectiveModel` (`patch:186`), overridden by `systemOneOwnershipModel` only when the context source is `CompositeRouteSourceAccount` (`patch:187-190`, helper `patch:390-403`), and passed to `SelectAccountWithLoadAwareness` (`patch:239`). Billing, channel mapping, `result.Model`, and the inflight estimate remain on `effectiveModel`/`req.baseModel` (`patch:177-182`, `patch:209`, `patch:342-344`).
- Fix in `ForwardDecisions`: direct account mapping first (`patch:1140-1141`); if none, `accountClaimedModel` returns the claim target of the public model (`patch:1141-1148`, helper `patch:1267-1286`), with the explicit `!= typesafe.JevLatestModel` guard; the body is rewritten only when the target differs (`patch:1152-1158`).
- The production-resolver test `TestGeminiDecisionsSystemOneBridgeServesAccountOwnedCompositeRoute` (`test_gemini_decisions_handler_test.go:749-820`) runs both `load_batch=false` and `load_batch=true` with three claims:
  - `jev-latest → gemini-decision-1`: sends `gemini-decision-1`; response model `gemini-decision-1`; cost $0.10.
  - `jev-latest → custom-decision-1`: sends `custom-decision-1`; response model `custom-decision-1`; `UsageLog.UpstreamModel = custom-decision-1`.
  - `jev-latest → jev-latest` (identity): sends `gemini-decision-1`; the TypeSafe alias never reaches Google.
- Pure Gemini groups and `CompositeRouteSourceExplicit` are unaffected: `systemOneOwnershipModel` and `accountClaimedModel` return `""` unless the source is account-owned, so selection and forwarding stay on the effective model. The existing pure-Gemini and explicit-route tests remain green in the unfiltered run.
- Residual edge (non-blocking): if an admin configures a channel mapping `gemini-decision-1 → jev-latest` **and** the account-owned route has the identity claim `jev-latest → jev-latest`, the channel mapping sets `effectiveModel = jev-latest`; `accountClaimedModel` returns `""` because `publicModel == model`, and the final fallback at `patch:1149-1151` leaves `jev-latest`, which would be sent. The tested identity case has no channel and sends `gemini-decision-1`. A one-line final guard (`if upstreamModel == typesafe.JevLatestModel { upstreamModel = GeminiDecisionsModel }`) would make "never" absolute. This needs two deliberate misconfigurations and is not a regression of a working route.
- Residual edge (non-blocking): for an account-owned route **with a channel mapping** on the canonical model, `accountClaimedModel` can override the channel-mapped upstream when the account has no direct mapping for that channel-mapped model. Billing remains on the channel-mapped `effectiveModel`; the upstream uses the claim target. The pure-Gemini and explicit channel-mapped paths are unaffected, and the account-owned bridge was previously a 503, so this is a new precedence rather than a regression. Add a test or gate the claim on `!channelMapping.Mapped` if the channel mapping must win.

### Structural cuts and N1/N2

- `decisions.go` 452 lines (`wc -l`), handler 415, service 230, `gateway.go` 730 (+19), `endpoint.go` 371 (+7), fixture 147 (+2).
- S1: no `sortedKeys` and no `sort` import; `slices.Sorted(maps.Keys(...))` at `decisions.go:87,92,243,304`.
- S2: `systemOneWireQuestion` (`decisions.go:118`) with `Instructions`/`Criteria` as `json.RawMessage`; the outbound body uses `map[string]systemOneWireQuestion` (`decisions.go:160`); the per-question `json.Marshal` is gone.
- S3: one `question %q: %w` wrap at `decisions.go:246`; the inner question/criteria errors are concise.
- S7: package comment now mentions the System One bridge (`patch:453-454`); the endpoint comment mentions both native and Gemini-served System One (`patch:10-11`).
- S8: `systemOneModelError` includes the Composite target (`patch:640-646`).
- N1: `projected` is built only from `questionTypes` (`patch:838-849`); the old copy of every upstream answer is gone. The protocol test expects the extra `"extra"` answer to be dropped (`test_gemini_decisions_protocol_test.go:278-282`).
- N2: `systemOnePromptBlocked` decodes `block_reason` and requires a nonblank value (`patch:865-875`). `prompt_feedback:{}`, `null`, blank, and message-only responses fall through to the missing-answer 502; `{"block_reason":"safety"}` returns `ErrDecisionsPromptBlocked` (`test_gemini_decisions_protocol_test.go:336-341`, `:344-369`; handler `:662`).
- `reqLog` is removed from `serveDecisions` (`patch:174`); both entry handlers still create it for body-read errors and audit (`patch:80-89`, `patch:135-144`), which is the only place it is needed.

### New test coverage (N5)

- Account-owned Composite: `test_gemini_decisions_handler_test.go:749-820`, both scheduler modes, three claims, real production resolver and scheduler; asserts wire model, response model, one call, cost, `UsageLog.Model`/`RequestedModel`/`UpstreamModel`.
- Ambiguous both-platform exact claim stays native: `test_gemini_decisions_routes_test.go:260-264`; asserts the native validator message, so the bridge is not selected.
- Full-stack `RegisterGatewayRoutes` `POST /v1/systemone` → middleware → `SystemOneDecisions` → synthetic upstream → translated 200: `test_gemini_decisions_routes_test.go:399-456`; asserts 200, `Content-Type: application/json`, exact translated body, exact wire body, one upstream request, `/v1/systemone` inbound and `/v1beta/decisions` upstream, `Model=gemini-decision-1`, `RequestedModel=jev-latest`.
- Strengthened native shapes: `test_gemini_decisions_handler_test.go:597-638`; sets a TypeSafe account and a synthetic TypeSafe upstream, asserts native 200, exact JSON body, path `/v1/systemone`, byte-exact forwarded body, and `RequestedModel=jev-latest`. The old `NotEqual(400)` weakness is gone.
- Edge cases: `state:""` (`protocol:144-146`), both-null `noul.criteria` omitted (`:147-149`), extra answer dropped (`:278-282`), `prompt_feedback:{}` → 502 vs `{"block_reason":"safety"}` → 400 (`:336-369`, handler `:662`), `response_model` billing source (`handler:823`).
- Test hygiene: all five files declare `//go:build unit` and the matching `// sub2api-package:` header; no `time.Sleep`; no weak `NotEqual` assertions in the new cases.

## Cleanup

The two temporary trees (`/tmp/sub2api-v026-bridge-recheck-ds` and `/tmp/sub2api-v026-bridge-recheck-pristine`) are moved to Trash before the callback. Only this report is written in the repository.
