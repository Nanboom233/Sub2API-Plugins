# Post-Rework-2 Read-Only Cross-Check (DeepSeek V4.1 Flash max)

Target worker: `t2k2` (Devin `DeepSeek V4.1 Flash max`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck2-deepseek.md`.
- Do NOT read `research/bridge-recheck2-gpt.md` or trust `research/implementation-report-bridge.md` claims without independent verification.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` checkout to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **Audit Rework 2 Changes (`B1-P` & `B1-C` + `gateway_forward.go` Hooks)**:
   - Inspect all 10 patched files in `plugins/gemini-decisions/patches/gemini-decisions.patch` (especially the new 6-line seam in `backend/internal/service/gateway_forward.go` and the refactored `GeminiDecisionsOwnershipModel`, `WithDecisionsBridgeRestriction`, `resolveDecisionsRestrictionModel`, `resolveDecisionsUpstreamModel` in `gemini_decisions_service.go`).
   - Verify whether BOTH residual edges from your earlier report are now cleanly resolved:
     1. `"jev-latest"` can never reach Google `/v1beta/decisions` (even with channel mapping or identity claim).
     2. Channel mapping wins over account ownership claim unless the account explicitly maps the channel-mapped model.
   - Verify whether `checkChannelPricingRestriction` + `isUpstreamModelRestrictedByChannel` align all 4 `BillingModelSource` values (`requested`, `channel_mapped`, `response_model`, `upstream`) in BOTH `load_batch=false` and `load_batch=true`, without affecting any non-bridge request.
   - Verify zero remaining bloat or subtle bugs, and confirm exact `wc -l` line counts of the patched files.
2. **Full Pristine Test & Composition Verification**:
   - Apply patch on pristine `v0.2.26` (`9494105c`), confirm `git apply --binary --check --whitespace=error-all`, 0 overlap with the other 3 plugins across all 10 patched files, `gofmt -l` empty.
   - Run **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → exit 0.
   - Run 5-package `go vet -mod=readonly -tags=unit` → exit 0.
   - Run TypeSafe (`./internal/pkg/typesafe`) & SystemOne (`-run 'SystemOne'` on `./internal/handler ./internal/service ./internal/server/routes`) regressions → exit 0.
   - Verify zero diffs to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `account_test_service_typesafe.go`.
   - Verify the 3 newly added handler test functions (`TestGeminiDecisionsSystemOneBridgeKeepsThePrefixedOwnershipKey`, `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel`, `TestGeminiDecisionsSystemOneBridgeKeepsUnchangedKeyPaths`) genuinely assert behavior with no sleeps or weak assertions.

## Output Format
Write `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck2-deepseek.md` with sections:
1. Verdict (`PASS` / `BLOCKED`)
2. Blocking Bugs (or `None`)
3. Remaining Redundancy / Bloat (or `None`)
4. Verified Evidence (commands, exit codes, exact `wc -l` counts)

Then run `hc send t1w2 '...'` with a concise factual summary.
