# Final Read-Only Cross-Check (DeepSeek V4.1 Flash max)

Target worker: `t2k2` (Devin `DeepSeek V4.1 Flash max`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck3-deepseek.md`.
- Do NOT read `research/bridge-recheck3-gpt.md`.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` checkout to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **B1-C-P Fix**: Verify `requestedBillingModel` strips `"models/"` once for `WithDecisionsBridgeRestriction`, `selectionModel` remains raw, and `ChannelUsageFields.ChannelMappedModel` strips `"models/"` alongside `OriginalModel`. Audit `TestGeminiDecisionsSystemOneBridgeRestrictsTheBareRequestedModel` (6 subtests: `load_batch=false/true` × 3 scenarios).
2. **NATIVE Fix**: Verify `ForwardDecisions` calls `resolveDecisionsUpstreamModel` ONLY when `decisionsBridgeRestrictionFromContext(ctx)` is present; native `/v1beta/decisions` preserves explicit `account.GetMappedModel` targets verbatim (`TestGeminiDecisionsNativeForwardKeepsTheAccountMappingTarget`).
3. **Full Gate Re-Run on Pristine `v0.2.26` (`9494105c`)**:
   - `git apply --binary --check --whitespace=error-all`, apply, 0 overlap across 10 files vs other 3 plugins, `gofmt -l` empty.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → exit 0.
   - 5-package `go vet -mod=readonly -tags=unit` → exit 0.
   - TypeSafe & SystemOne regressions → exit 0.

Write concise report (`Verdict`, `Blocking Bugs`, `Remaining Redundancy / Bloat`, `Verified Evidence`) to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck3-deepseek.md`, then `hc send t1w2 '...'`.
