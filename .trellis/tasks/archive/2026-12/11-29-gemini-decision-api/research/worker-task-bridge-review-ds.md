# Independent Cross-Check Review (DeepSeek max): `POST /v1/systemone` → Gemini Decisions Implementation

You are conducting a STRICT, independent, READ-ONLY cross-check of the bridge implementation written by GLM-5.4.
Do NOT edit any repository files or plugins. Do NOT read `research/bridge-review-gpt.md` if it exists.
Do NOT trust `implementation-report-bridge.md` on faith — verify every claim directly from files.
Write your complete report ONLY to:
`.trellis/tasks/11-29-gemini-decision-api/research/bridge-review-deepseek.md`.

## Read First

1. `.trellis/tasks/11-29-gemini-decision-api/{prd.md,design.md,implement.md,check.jsonl}`
2. `.trellis/tasks/11-29-gemini-decision-api/research/plan-audit-gpt.md`
3. Every single line of `plugins/gemini-decisions/patches/gemini-decisions.patch` (all ~1,210 lines)
4. Every single line of the 5 test files under `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`

## Mandatory Checks (cite exact file:line for every finding)

1. **RUTHLESS ANTI-BLOAT & STRUCTURAL REDUNDANCY AUDIT (TOP PRIORITY!)**:
   - **`decisions.go` jumped from 100 lines to 432 lines (+332 lines!)**. Audit EVERY function and line in `decisions.go`! Why is it 332 lines? Identify:
     - Any redundant JSON decoding/encoding passes, custom token walkers, duplicated validation helpers, single-call wrappers, overly verbose field-by-field parsing, or Google-schema duplication that was supposed to be cut!
     - Estimate concrete removable lines and show the exact cleaner Go structure if bloat exists.
   - **`gemini_decisions_handler.go` jumped from 236 lines to 379 lines (+143 lines!)**. Audit `serveDecisions`, `GeminiV1BetaDecisions`, and `SystemOneDecisions` line-by-line:
     - Any duplicated blocks, bloated `if req.systemOne` sprawl, unnecessary helpers, or regressions on `/v1beta/decisions` (`googleErrorWithType`, `tokenInflightEstimate`, single-attempt loop, no 503 exclusion reset)?
   - **`gemini_decisions_service.go`, `routes/gateway.go`, `endpoint.go`**: check every added/deleted line for minimalism and cleanliness.
2. **Protocol Translation Correctness (`TranslateSystemOneRequest` & `TranslateDecisionsResponse`)**:
   - Check EVERY contract in `prd.md` R9 and `design.md` §5:
     - Model admission (`jev-latest`, `gemini-decision-1`, `models/gemini-decision-1`, Composite `resolvedModel`, whitespace rejection).
     - `state` (string verbatim, object/array compact JSON preserving exact big integers/floats, missing/`null`/primitive 400).
     - `questions` (`noul`/`choice`/`score`, non-blank `instructions`, `noul.criteria` rename `true`/`false` → `true_description`/`false_description` with `""` allowed & `null` omitted & extra/non-string rejected, `choice.criteria` `null`→`""` & `""` allowed & non-string rejected, `score.criteria` non-blank strings).
     - `stream` (`true` → exact error `"typesafe system one does not support streaming"`, `false`/`null`/absent dropped, non-bool 400), `assets` & unknown keys rejected, lone non-canonical `"MODEL"`/`"TRUE"` rejected, trailing JSON garbage rejected.
     - Response: exact JSON numbers via `json.RawMessage`, `"type"` verified if present and synthesized if omitted upstream, strict JSON number token check for `noul`/`score` and non-empty string for `choice`, non-null `prompt_feedback` object + empty `answers` → `ErrDecisionsPromptBlocked` (400 + `MarkOpsRequestScopedError`, NO `response_error`), `"prompt_feedback": null` + empty `answers` → 502 + `RecordDecisionsResponseError`, `usage` taken from `result.Usage` (no re-parse).
     - **CRITICAL EDGE CASE CHECK**: What if `responseBody` has `prompt_feedback: {"block_reason":"safety"}` AND non-empty `answers`? What if `answers` contains EXTRA unknown question keys? What if `noul.criteria` has `{"true": null, "false": null}` (both null -> omit `criteria` or send `{}`)? What if `state` is `""` (empty string — valid in TypeSafe)? Check every edge case!
3. **Original TypeSafe Non-Breakage & Composite Routing**:
   - Verify 0 edits to `handler/gateway_systemone.go`, `service/gateway_systemone.go`, `pkg/typesafe/*`, `billing_service.go`, `content_moderation_input.go`, `prompt_snapshot.go`.
   - Verify pure TypeSafe, mixed Composite with empty/wildcard Gemini mapping, ambiguous claims, and non-Gemini platforms stay on native `GatewayHandler.SystemOne`.
   - Verify `endpoint.go` keeps `PlatformTypeSafe` untouched before `PlatformGemini`.
4. **Error Handling, Billing, Mandatory Usage, Ops & Non-Replay**:
   - Mandatory usage submitted BEFORE response translation on all accepted 2xx calls (including `prompt_feedback` 400, answer mismatch 502, client cancel after read).
   - `HashUsageRequestPayload(req.clientBody)` uses original `clientBody`, not `wireBody`.
   - `channelUsageFields.OriginalModel` strips `models/` cleanly without breaking `jev-latest`.
   - Terminal `*GeminiDecisionsUpstreamError`: 400/413/422 keep status + fixed message; others → 502 + fixed message; failover exhausted uses nil-guarded `handleFailoverExhausted` / `handleFailoverExhaustedSimple`.
   - No `ChannelHasExplicitModelPricing` or hidden billing-source override, no `setActualUpstreamEndpoint`.
   - Zero secret/body/prompt logging added.
5. **Test Quality & Overlap**:
   - Verify all 5 test files declare `//go:build unit` + `// sub2api-package:`, zero test files in patch, 0 file overlap with `codex-candy-eval`, `gemini-signature-rectifier`, `sub2api-quota-extension`.
   - Check for tautological tests, duplicate test assertions, sleeps, or missing AC8 / TypeSafe-regression cases.

## Output Format

Group findings strictly as:
- **Blocking Bugs**
- **Structural Redundancy / Bloat to Cut** (especially `decisions.go` 432L & `handler` 379L — give exact removable line estimates!)
- **Nitpicks**
- **Verified Clean**

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
