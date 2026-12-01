# Post-Rework Read-Only Verification (Codex GPT-6.1-Sol high)

Target worker: `t2kj` (`GPT-6.1-Sol high`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck-gpt.md`.
- Do NOT read `research/bridge-recheck-deepseek.md` or rely on `research/implementation-report-bridge.md` claims without verifying directly.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` checkout to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **B1 Verification (Real Ownership Resolver + Real Scheduler)**:
   - Inspect `systemOneOwnershipModel`, `selectionModel`, and `accountClaimedModel` in `plugins/gemini-decisions/patches/gemini-decisions.patch`.
   - Check EVERY edge case:
     - `model_mapping = {"jev-latest": "gemini-decision-1"}`, `{"jev-latest": "custom-decision-1"}`, `{"jev-latest": "jev-latest"}`, `{"jev-latest": "models/custom-decision-1"}`.
     - Both `load_batch=false` AND `load_batch=true`.
     - Pure Gemini group with account `{"gemini-decision-1": "gemini-decision-1"}` and Composite `explicit` route with `{"gemini-decision-1": "gemini-decision-1"}` — confirm B1 fix did NOT break them!
     - Channel mapping + Composite account ownership interaction (e.g., channel maps `gemini-decision-1` → another model, or channel billing source `requested`/`channel_mapped`/`upstream`/`response_model`).
     - Does `accountClaimedModel` or `systemOneOwnershipModel` have any dead branch, redundant check, or edge-case bug (e.g., `CompositeRouteSourceFromContext` when `RequestedPublicModelFromContext` is empty or `models/` prefixed)?
2. **B2 Verification (Unfiltered 5-Package Gate)**:
   - Clone pristine `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`, unauthenticated HTTPS), apply `plugins/gemini-decisions/patches/gemini-decisions.patch`, stage all 5 flat plugin tests, and run:
     - `git apply --binary --check` + `git diff --check` (standalone AND 4-plugin lexical order; confirm 0 file overlap with the other 3 plugins).
     - `gofmt -l` on all patched Go files and all 5 test files.
     - **UNFILTERED** 5-package `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`.
     - 5-package `go vet -mod=readonly -tags=unit ...`.
     - TypeSafe & SystemOne regressions (`./internal/pkg/typesafe` + `-run 'SystemOne'` on `./internal/handler ./internal/service ./internal/server/routes`).
3. **Structural Redundancy & N1/N2 Verification**:
   - Confirm `sortedKeys` and manual sort blocks are gone (`slices.Sorted(maps.Keys(...))` used), `systemOneWireQuestion` struct used, single `stream` decode, single `question %q: %w` wrap, `reqLog` removed from `serveDecisions`.
   - Confirm N1 (only requested `questionTypes` projected, extra unknown answers dropped) and N2 (`ErrDecisionsPromptBlocked` requires non-blank `block_reason`; `{}` falls through to 502 + `RecordDecisionsResponseError`).
   - Flag any remaining structural redundancy or unnecessary lines (especially checking `gemini_decisions_service.go` 220 lines and `gemini_decisions_handler.go` 400 lines).
4. **TypeSafe Non-Breakage & Test Strength**:
   - Confirm zero edits to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `account_test_service_typesafe.go`.
   - Audit the new tests: ambiguous both-platforms exact claim, full-stack `RegisterGatewayRoutes` bridge 200, and strengthened native TypeSafe forwarding 200 test.
5. **Artifacts & Workspace Hygiene**:
   - Check all 20 binaries (`dist/build/` and `plugins/gemini-decisions/dist/build/`) exist, are strictly newer than latest edit in `plugins/gemini-decisions/`, and Darwin arm64 `-version` prints `0.2.26`.
   - Check 13 shared build-kit files match SHA-256 across all 6 repos.
   - Check 0 commits created, `.vscode/` & root `README.md` & `.trellis/spec/` untouched.

## Output Format
Write `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck-gpt.md` with sections:
1. Verdict (`PASS` / `BLOCKED`)
2. Blocking Bugs (or `None`)
3. Remaining Redundancy / Bloat (or `None`)
4. Verified Evidence (exact commands, exit codes, line counts, binary timestamps)

Then run `hc send t1w2 '...'` with a concise factual summary.
