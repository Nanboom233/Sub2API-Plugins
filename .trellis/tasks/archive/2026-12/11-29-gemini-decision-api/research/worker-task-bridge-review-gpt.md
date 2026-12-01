# Independent Final Review (Codex GPT high — Read-Only Check): `POST /v1/systemone` → Gemini Decisions

You are a fresh, independent, READ-ONLY reviewer (`codex gpt` check only). Do NOT modify any repository files or plugins.
Do NOT read `research/implementation-report-bridge.md` or `research/bridge-review-deepseek.md`. Judge the actual files directly against pristine `v0.2.26`.
Write your complete report ONLY to:
`.trellis/tasks/11-29-gemini-decision-api/research/bridge-review-gpt.md`.

## Read First

1. `.trellis/tasks/11-29-gemini-decision-api/{prd.md,design.md,implement.md,check.jsonl}`
2. `.trellis/spec/backend/` (`index.md`, `directory-structure.md`, `error-handling.md`, `logging-guidelines.md`, `quality-guidelines.md`, `minimal-linux-delivery.md`, `gemini-decisions.md`) and `.trellis/spec/guides/{code-reuse,cross-layer}-thinking-guide.md`
3. `.trellis/tasks/11-29-gemini-decision-api/research/plan-audit-gpt.md`
4. Every line of `plugins/gemini-decisions/patches/gemini-decisions.patch`
5. Every line of the 5 test files under `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`

## Mandatory Execution & Audit Steps

1. Clone pristine `Wei-Shaw/sub2api` `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) into `/tmp/sub2api-v026-bridge-review-gpt` via unauthenticated HTTPS (`git -c credential.helper= clone --depth 1 --branch v0.2.26 https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-bridge-review-gpt`). Verify `git rev-parse HEAD`. Do NOT use `gh` or authenticated Git.
2. Verify standalone `git apply --binary --check`, apply `plugins/gemini-decisions/patches/gemini-decisions.patch`, verify `git diff --check`, and verify `gofmt -l` on all patched/new Go files and all 5 test files.
3. Also verify 4-plugin lexical apply (`codex-candy-eval` → `gemini-decisions` → `gemini-signature-rectifier` → `sub2api-quota-extension`) in a second clean worktree (or clean reset) and confirm 0 file overlap and 0 test files inside `gemini-decisions.patch`.
4. Stage the 5 plugin test files and run:
   - `go test -mod=readonly -tags=unit -count=1 -run 'Test(Decisions|GeminiDecisions)' ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`
   - `go vet -mod=readonly -tags=unit ./internal/pkg/geminidecisions ./internal/service ./internal/handler ./internal/server/routes ./internal/securityaudit`
   - Upstream TypeSafe regression suites:
     `go test -mod=readonly -tags=unit -count=1 ./internal/pkg/typesafe`
     `go test -mod=readonly -tags=unit -count=1 -run 'SystemOne' ./internal/handler ./internal/service ./internal/server/routes`
   (Do NOT run the full build scripts.)
5. Audit ruthlessly against EVERY requirement below (cite exact `file:line`):
   - **Structural Redundancy & Bloat**: Why did `decisions.go` grow to ~432 lines and `gemini_decisions_handler.go` to ~379 lines? Hunt down every redundant helper, duplicate validation, verbose branch, dead code, pass-through wrapper, crowded line, or over-engineering. Give concrete cuts and line counts!
   - **TypeSafe Non-Breakage**: Verify pure TypeSafe, mixed Composite (empty/wildcard Gemini mapping vs exact claim), ambiguous claims, `typesafe.Evaluate`, `account_test_service_typesafe`, `billing_service.go`, and `endpoint.go` are 100% preserved. Check that the mixed-Composite route test actually exercises the REAL ownership resolver, not a mock stub!
   - **Request/Response Translation Edge Cases**: Model variants, Composite body rewrite, `state` compaction & exact numbers, `noul.criteria` rename / `null` / `""` / extra keys, `choice.criteria` `null→""`, `score.criteria` non-blank strings, `instructions` non-blank strings, `stream`, `assets`, unknown/non-canonical keys, trailing JSON, omitted upstream `"type"` synthesis, exact JSON number token checks on `noul`/`score`, non-empty string on `choice`, non-null `prompt_feedback` object vs `"prompt_feedback": null`, extra answer keys.
   - **Handler / Service / Billing / Ops / Non-Replay**: `serveDecisions` preserves all `/v1beta/decisions` contracts (`googleErrorWithType`, `tokenInflightEstimate(req.baseModel, ...)`, single-attempt / no-503-reset, raw 2xx + fixed JSON Content-Type); mandatory usage submitted BEFORE response translation; `HashUsageRequestPayload(req.clientBody)`; `MarkOpsRequestScopedError` on `prompt_feedback` 400 (NO `response_error`); `RecordDecisionsResponseError` reused by both `ForwardDecisions` and `SystemOneDecisions`; terminal error masking vs nil-guarded `handleFailoverExhausted`; no hidden billing override; no `setActualUpstreamEndpoint`; zero private-data logging.
   - **Artifact & Build Hygiene**: Verify 20 existing binaries in `plugins/gemini-decisions/dist/build/` and root `dist/build/` are strictly newer than latest source edit, both Darwin arm64 report `0.2.26`, 13 build-kit files match across 6 repos, `.vscode/` and `.trellis/spec/` and root `README.md` untouched, 0 commits created.
6. Move `/tmp/sub2api-v026-bridge-review-gpt` (and any second temp tree) to `~/.Trash` when done.

## Report Format

Group findings strictly as:
- **Blocking Bugs**
- **Structural Redundancy / Bloat to Cut** (exact lines & estimated savings)
- **Nitpicks**
- **Verified Clean** (exact test/vet/overlap/binary evidence)

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
