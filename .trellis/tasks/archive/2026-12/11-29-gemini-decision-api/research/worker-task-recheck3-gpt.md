# Final Read-Only Verification (Codex GPT-6.1-Sol high)

Target worker: `t2kj` (`GPT-6.1-Sol high`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck3-gpt.md`.
- Do NOT read `research/bridge-recheck3-deepseek.md`.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` checkout to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **B1-C-P Fix**: Inspect `serveDecisions` in `gemini_decisions_handler.go`: confirm `selectionModel` stays raw (`GeminiDecisionsOwnershipModel`), `requestedBillingModel` strips `"models/"` once and feeds `WithDecisionsBridgeRestriction`, and `channelUsageFields.ChannelMappedModel` strips `"models/"` alongside `OriginalModel`. Verify `TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel` covers all 3 scenarios × both `load_batch=false` & `load_batch=true`.
2. **NATIVE Fix**: Inspect `ForwardDecisions` in `gemini_decisions_service.go`: confirm `resolveDecisionsUpstreamModel` runs ONLY when `decisionsBridgeRestrictionFromContext(ctx)` is present; native `/v1beta/decisions` preserves verbatim `account.GetMappedModel(model)` (stripping `"models/"` only on target). Verify `TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget`.
3. **Full Gate Re-Run on Pristine `v0.2.26` (`9494105c`)**:
   - Standalone + 4-plugin lexical apply (`git apply --binary --check`, apply, `git diff --check`, 0 overlap across 10 files vs other 3 plugins).
   - `gofmt -l` empty on all 10 patched Go files and 5 test files.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → exit 0.
   - 5-package `go vet -mod=readonly -tags=unit` → exit 0.
   - TypeSafe (`./internal/pkg/typesafe`) & SystemOne (`-run 'SystemOne'`) regressions → exit 0.
   - Confirm 0 diffs on `gateway_scheduling.go`, `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `account_test_service_typesafe.go`.
4. **Artifacts**: Confirm all 20 binaries are strictly newer than latest edit under `plugins/gemini-decisions/` (`07:03:15`), Darwin arm64 `-version` = `Sub2API 0.2.26`, 13-file 6-repo SHA-256 parity, 0 commits, `.vscode/`/`README.md`/`.trellis/spec/` untouched.

Write concise report (`Verdict`, `Blocking Bugs`, `Remaining Redundancy / Bloat`, `Verified Evidence`) to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck3-gpt.md`, then `hc send t1w2 '...'`.
