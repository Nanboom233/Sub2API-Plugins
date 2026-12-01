# Post-Rework Read-Only Cross-Check (DeepSeek V4.1 Flash max)

Target worker: `t2k2` (Devin `DeepSeek V4.1 Flash max`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`
Pristine upstream base: `v0.2.26` = `9494105c7e350937a61bd78b3f913a5a10867f58`

## Rules
- **STRICTLY READ-ONLY** on production code, plugin tests, `.trellis/spec/`, `.vscode/`, and root `README.md`.
- Write ONLY your verification report to `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck-deepseek.md`.
- Do NOT read `research/bridge-recheck-gpt.md` or trust `research/implementation-report-bridge.md` claims without independent verification.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.
- Move any temporary `/tmp` directory to `/Users/minami/.Trash/...` before reporting done.

## What to Verify
1. **B2 (Unfiltered 5-Package Test Gate & Upstream Fixture Patch)**:
   - Note: per `.trellis/spec/backend/directory-structure.md:85` ("When a native contract changes, patch its existing upstream test fixtures as needed", matching `sub2api-quota-extension`), the rework patched 2 lines in existing upstream `backend/internal/server/routes/prompt_audit_route_coverage_test.go` (still 0 new plugin test files in the patch, 0 overlap with the other 3 plugins).
   - Verify on a pristine `v0.2.26` (`9494105c`) tree with patch applied and the 5 flat tests staged:
     - `git apply --binary --check`, `git diff --check`, `gofmt -l`.
     - **UNFILTERED** `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit` → confirm `exit 0` and specifically that `TestEveryGatewayPOSTRouteIsClassifiedForPromptAuditCoverage` passes!
     - `go vet -mod=readonly -tags=unit` on all 5 packages.
     - TypeSafe & SystemOne regressions (`./internal/pkg/typesafe` + `-run 'SystemOne'` on `./internal/handler ./internal/service ./internal/server/routes`).
2. **B1 (Exact Gemini Ownership Claim Fix)**:
   - Audit `systemOneOwnershipModel`, `selectionModel` usage in `serveDecisions`, and `accountClaimedModel` in `ForwardDecisions` against pristine `composite_platform.go:236` and `gateway_scheduling.go:2631-2634` (both `load_batch=false` and `load_batch=true`).
   - Verify no regression for pure Gemini groups, `CompositeRouteSourceExplicit`, or channel-mapped routes, and verify `"jev-latest"` is never sent to Google `/v1beta/decisions`.
3. **Structural Audit of Cuts & N1/N2**:
   - Inspect exact line counts and diffs of `decisions.go` (429L), `gemini_decisions_handler.go` (400L), `gemini_decisions_service.go` (220L), `gateway.go`, `endpoint.go`, and `prompt_audit_route_coverage_test.go`.
   - Confirm S1–S3, S7–S8, N1 (drop unknown extra answers), N2 (require non-blank `block_reason` for `ErrDecisionsPromptBlocked`), and `reqLog` removal are clean and introduce zero new bloat or subtle bugs.
4. **Test Gaps Verification (N5)**:
   - Verify the newly added tests genuinely assert behavior (no weak assertions, no `time.Sleep`):
     - `TestGeminiDecisionsSystemOneBridgeServesAccountOwnedCompositeRoute` (`load_batch=false` & `true`, 3 mappings).
     - Ambiguous both-platforms exact claim stays on native TypeSafe.
     - Full-stack `RegisterGatewayRoutes` `POST /v1/systemone` → middleware → `SystemOneDecisions` → synthetic upstream → translated 200.
     - Strengthened `TestGeminiDecisionsSystemOneNativeShapesStayNative` actually exercises native TypeSafe forwarding.
     - Edge cases: `state: ""`, `noul.criteria` both null, `prompt_feedback: {}` → 502 vs `{"block_reason":"safety"}` → 400, extra answer dropped, `response_model` billing source.

## Output Format
Write `.trellis/tasks/11-29-gemini-decision-api/research/bridge-recheck-deepseek.md` with sections:
1. Verdict (`PASS` / `BLOCKED`)
2. Blocking Bugs (or `None`)
3. Remaining Redundancy / Bloat (or `None`)
4. Verified Evidence (commands, exit codes, exact line counts)

Then run `hc send t1w2 '...'` with a concise factual summary.
