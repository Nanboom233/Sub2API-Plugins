# Post-Rework-2 Read-Only Verification (Codex GPT-6.1-Sol high)

Target worker: `t2kj` (`GPT-6.1-Sol high`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck2-gpt.md`.
- Do NOT read `research/bridge-recheck2-deepseek.md` or trust `research/implementation-report-bridge.md` claims without independent verification.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` checkout to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **B1-P Verification (`models/`-Prefixed Public Ownership Key)**:
   - Audit `GeminiDecisionsOwnershipModel`, `serveDecisions` selection model, and `resolveDecisionsUpstreamModel` in `plugins/gemini-decisions/patches/gemini-decisions.patch`.
   - Confirm raw public key is preserved (no `models/` strip on lookup key, no duplicate `systemOneOwnershipModel`, no redundant `TrimSpace`/`publicModel == ""`), and `models/` is stripped only on mapped targets.
   - Verify `TestGeminiDecisionsSystemOneBridgeKeepsThePrefixedOwnershipKey` passes for all 3 mappings × both `load_batch=false` and `load_batch=true`.
2. **B1-C Verification (`RestrictModels` Alignment Across All 4 Billing Sources)**:
   - Audit `WithDecisionsBridgeRestriction`, `resolveDecisionsRestrictionModel`, `resolveDecisionsUpstreamModel`, and the two 3-line hooks in `backend/internal/service/gateway_forward.go` (`checkChannelPricingRestriction` and `isUpstreamModelRestrictedByChannel`) against pristine `v0.2.26` `gateway_scheduling.go` and `gateway_forward.go`.
   - Check every path in BOTH `load_batch=false` AND `load_batch=true` to confirm NO third restriction hook or mismatch remains:
     - `requested` (pure Gemini + Composite)
     - `channel_mapped` (mapped & unmapped)
     - `response_model`
     - `upstream` (identity `jev-latest -> jev-latest`, custom claim, channel-mapped)
   - Confirm non-bridge requests (native `/v1beta/decisions`, native `/v1/systemone`, Claude/OpenAI/Gemini) are 100% untouched.
   - Confirm `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel` (18 subtests) and `TestGeminiDecisionsSystemOneBridgeKeepsUnchangedKeyPaths` (4 subtests) genuinely assert real behavior.
3. **Full Gate Re-Run on Pristine `v0.2.26` (`9494105c`)**:
   - Standalone `git apply --binary --check`, apply, `git diff --check`.
   - 4-plugin lexical apply (`codex-candy-eval`, `gemini-decisions`, `gemini-signature-rectifier`, `sub2api-quota-extension`), confirming 0 file overlap across all 10 patched files vs the other 3 plugins.
   - `gofmt -l` empty on all 10 patched Go files and all 5 test files.
   - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → exit 0.
   - 5-package `go vet -mod=readonly -tags=unit` → exit 0.
   - TypeSafe (`./internal/pkg/typesafe`) & SystemOne (`-run 'SystemOne'`) regressions → exit 0.
   - Confirm 0 diffs on `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `account_test_service_typesafe.go`.
4. **Structural Cleanliness & Artifacts**:
   - Verify `translateSystemOneQuestion` simplification and check whether any material redundancy or bug remains in the 10 patched files.
   - Verify all 20 binaries (`dist/build/` and `plugins/gemini-decisions/dist/build/`) exist, are strictly newer than latest edit under `plugins/gemini-decisions/`, and Darwin arm64 `-version` prints `Sub2API 0.2.26`.
   - Verify 13 shared build-kit files SHA-256 parity across all 6 repos, 0 commits created, `.vscode/` & root `README.md` & `.trellis/spec/` untouched.

## Output Format
Write `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck2-gpt.md` with sections:
1. Verdict (`PASS` / `BLOCKED`)
2. Blocking Bugs (or `None`)
3. Remaining Redundancy / Bloat (or `None`)
4. Verified Evidence (commands, exit codes, exact `wc -l` counts, binary timestamps)

Then run `hc send t1w2 '...'` with a concise factual summary.
