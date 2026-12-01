# Read-Only Plan Audit (GPT high): Spec Compliance, Anti-Redundancy & Zero TypeSafe Breakage

You are a fresh, independent, READ-ONLY plan & codebase auditor. Do NOT modify any repository files or plugins.
Write your complete report ONLY to:
`.trellis/tasks/11-29-gemini-decision-api/research/plan-audit-gpt.md`.

## Goal

Audit the proposed plan for adding `POST /v1/systemone → Gemini Decisions` routing (`prd.md` R9/AC8, `design.md` §5, `implement.md` §6) against:
1. Pristine Sub2API `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) real source code — ESPECIALLY proving **zero breakage or traffic hijacking of original TypeSafe API functionality**.
2. Ruthless **anti-redundancy** (`chief-coordinator` §3 + `.trellis/spec/guides/code-reuse-thinking-guide.md`).
3. Full **`.trellis/spec/` compliance**.

## Mandatory Steps

1. Read:
   - `.trellis/tasks/11-29-gemini-decision-api/{prd.md,design.md,implement.md,implement.jsonl,check.jsonl}`
   - All active specs under `.trellis/spec/backend/` and `.trellis/spec/guides/`
   - Current `plugins/gemini-decisions/patches/gemini-decisions.patch`
2. Clone pristine `Wei-Shaw/sub2api` `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) into `/tmp/sub2api-v026-planaudit` using unauthenticated HTTPS (`git -c credential.helper= clone --depth 1 --branch v0.2.26 https://github.com/Wei-Shaw/sub2api.git /tmp/sub2api-v026-planaudit`). Verify `git rev-parse HEAD`. Do NOT use `gh` or authenticated Git.
3. Verify ALL of these critical questions directly in pristine `v0.2.26` source (cite exact `file:line`):
   - **T1 (CRITICAL — Original TypeSafe non-breakage & Composite hijack check)**:
     Trace `backend/internal/service/composite_route_resolver.go:1-240`, `backend/internal/service/composite_platform.go`, `backend/internal/server/routes/gateway.go:199-230, 559-630, 685-715`, `backend/internal/handler/gateway_systemone.go`, `backend/internal/service/gateway_systemone.go`, `backend/internal/pkg/typesafe/*`, `backend/internal/handler/endpoint.go`, `backend/internal/service/billing_service.go`, and `backend/internal/service/account_test_service_typesafe.go`.
     Check EVERY scenario:
     - Pure `PlatformTypeSafe` group calling `POST /v1/systemone` (`jev-latest`, invalid model, invalid body, stream=true, 400/429/500, billing, moderation, prompt audit, endpoint metadata).
     - `PlatformComposite` group containing BOTH TypeSafe and Gemini accounts (including a Gemini account with empty `model_mapping`!) with NO explicit route, calling `POST /v1/systemone` with `model: "jev-latest"`! Does `composite_route_resolver.go` account-ownership matching EVER resolve `jev-latest` to `PlatformGemini` and hijack TypeSafe traffic?!
     - `PlatformComposite` group with ONLY TypeSafe accounts, or explicit route to TypeSafe, or unknown model.
     - Non-TypeSafe / non-Gemini groups (`PlatformAnthropic`, `PlatformOpenAI`, `PlatformAntigravity`) calling `POST /v1/systemone`.
     - Existing TypeSafe moderation client (`typesafe.Evaluate`), account test (`account_test_service_typesafe.go`), and `fallbackPrices["jev-latest"]` (`$0.042/1M`).
     - Any other caller of `DeriveUpstreamEndpoint` or `EndpointSystemOne` affected by adding `|| inbound == EndpointSystemOne` under `PlatformGemini` in `endpoint.go`.
   - **R1 (Anti-redundancy — Custom JSON duplicate/case-key walker vs `rejectConflictingFields`)**:
     Read `backend/internal/server/middleware/request_field_conflict.go` and `backend/internal/pkg/typesafe/systemone.go:173-202`!
     What does `rejectConflictingFields` ALREADY reject on `POST /v1/systemone` before the handler runs? How big is a real duplicate/case-key checker vs `json.Unmarshal`, and what is the MINIMUM non-bloated validation needed in `TranslateSystemOneRequest`?
   - **R2 (Anti-redundancy — `ChannelHasExplicitModelPricing`)**:
     Read `backend/internal/service/gateway_usage_billing.go:925-960, 1105-1185`.
     Is `ChannelHasExplicitModelPricing` genuinely needed to protect a pure Gemini group with `billing_model_source = "requested"`, OR is it speculative bloat / wrong against the user's rule ("follow the API key's actual group")? Check what happens on `requested`, `channel_mapped`, `upstream`, `response_model`, and default (no channel).
   - **R3 (Anti-redundancy — `endpoint.go` vs `setActualUpstreamEndpoint`)**:
     Read `backend/internal/handler/endpoint.go:220-360` and `backend/internal/handler/ops_error_logger.go` (where upstream endpoint is read).
     Do we need BOTH `endpoint.go` (`|| inbound == EndpointSystemOne`) AND `setActualUpstreamEndpoint(c, EndpointGeminiV1BetaDecisions)` in `serveDecisions`, or is one redundant? Prove with exact lines!
   - **R4 (Anti-redundancy — `serveDecisions` + `decisionsRequest` + `decisions.go` vs `systemone_bridge.go`)**:
     Inspect `plugins/gemini-decisions/patches/gemini-decisions.patch` (`gemini_decisions_handler.go` + `decisions.go` + `gemini_decisions_service.go`).
     Is extracting `serveDecisions` with a plain `decisionsRequest` struct (`systemOne bool`) minimal and clean, or does it introduce awkward branching/regressions on existing `GeminiV1BetaDecisions` (`googleError` vs `googleErrorWithType`, `googleClientErrorType`, `tokenInflightEstimate`, `RecordUsage`)?
   - **R5 (Anti-redundancy — `TranslateDecisionsResponse` vs `ParseUsage` & `prompt_feedback` ops)**:
     Check `backend/internal/handler/ops_error_logger.go:2240-2270` (`MarkOpsRequestScopedError`) and `gemini_decisions_service.go` (`RecordDecisionsResponseError`). Verify whether `service.MarkOpsRequestScopedError` even exists with that exact signature in `v0.2.26`, and whether `TranslateDecisionsResponse` does any redundant parsing or over-validation!
   - **R6 (Zero overlap & spec compliance)**:
     Verify all 8 files in the proposed plan have 0 overlap with `codex-candy-eval`, `gemini-signature-rectifier`, and `sub2api-quota-extension`, and check every requirement against `.trellis/spec/`.
4. Move `/tmp/sub2api-v026-planaudit` to `~/.Trash/sub2api-v026-planaudit-20261201` when done.

## Report Format

Write `.trellis/tasks/11-29-gemini-decision-api/research/plan-audit-gpt.md` grouped by:
1. **TypeSafe Non-Breakage Verdict** (PASS / RISK with exact `file:line` traces for every scenario, especially Composite mixed accounts!)
2. **Real Redundancy / Over-Engineering to Cut from the Plan** (exact cuts + simpler replacements)
3. **Plan Defects / Missing Symbols / Edge Cases** (e.g. non-existent helpers, wrong signatures, billing bugs)
4. **Verified Sound Plan Elements**

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
