# Worker task: Upstream Sub2API v0.2.26 audit for Gemini Decision API plugin (READ-ONLY on repo)

Callback terminal: t1t1. Only you run `hc send t1t1`; your subagents must never run `hc send`.

## Goal

Research pristine upstream `Wei-Shaw/sub2api` at `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`, public
unauthenticated clone in `/tmp`) and existing local plugin conventions (`plugins/gemini-signature-rectifier` and
`plugins/sub2api-plugin-template`), so we can design a clean, minimal new plugin supporting Gemini Decision API
(`POST /v1beta/decisions`, `models/gemini-decision-1`).

## Steps

1. **Search `v0.2.26` for existing references**:
   - Grep pristine `v0.2.26` for `decision`, `decisions`, `gemini-decision`, `systemone`, `SystemOne`.
   - Report every match with file:line (including pricing JSON/tables, model catalogs, channel defaults, frontend,
     routes, handlers, services, tests).
2. **Study `POST /v1/systemone` end-to-end in `v0.2.26`**:
   - Trace the complete architecture of `systemone` as upstream's reference for a new non-standard endpoint:
     routes, auth/rate-limit/concurrency middleware, request parsing & model extraction, account selection &
     sticky sessions, upstream request construction (API key vs OAuth vs Vertex vs relays), headers/body passthrough
     vs transformation, retry/failover/rate-limit handling, streaming vs non-streaming, usage/token/cost/billing
     recording, ops error logging, pricing lookup, and unit tests.
3. **Study `/v1beta` and `/antigravity/v1beta` end-to-end in `v0.2.26`**:
   - Trace `backend/internal/server/routes/gateway.go`, `backend/internal/handler/gemini_v1beta_handler.go`,
     `backend/internal/service/gemini_messages_compat_service.go` (specifically `ForwardNative` and account
     target routing: API key / relay, AI Studio OAuth, Code Assist OAuth `/v1internal`, Vertex ServiceAccount),
     `backend/internal/handler/antigravity_gateway_handler.go`, `backend/internal/service/antigravity_gateway_service.go`,
     and `GeminiV1BetaListModels`.
   - Identify exact reusable functions/methods in `GeminiV1BetaHandler`, `GeminiMessagesCompatService`,
     `GatewayService`, `BillingService`, `PricingService`, and `AntigravityGatewayService` so our plugin reuses
     upstream infrastructure instead of duplicating routing, auth, retry, or billing code.
   - Check how `gemini-signature-rectifier` and `codex-candy-eval` and `sub2api-quota-extension` patch any
     overlapping files (`gateway.go`, `gemini_v1beta_handler.go`, `gemini_messages_compat_service.go`,
     `wire.go`, `wire_gen.go`, etc.) so our new plugin's patch has ZERO merge conflicts with existing plugins in
     combined lexical builds!
4. **Check public unauthenticated GitHub info (NO GitHub credentials, NO `gh`)**:
   - Using unauthenticated public `curl` (`https://api.github.com/repos/Wei-Shaw/sub2api/issues/7922`, `.../7929`,
     and PR diff/comments if public and rate-limit allows), inspect PR #7922 and Issue #7929 to see upstream's
     design conventions, data models, billing/usage semantics, and how upstream thinks about `decisions` vs
     `systemone` vs Gemini `v1beta/decisions`. If rate-limited, report that cleanly and skip.
5. **Check local new-plugin conventions**:
   - Inspect `plugins/gemini-signature-rectifier` and `plugins/sub2api-plugin-template` layout, files, license,
     workflow, `scripts/build.py` discovery order (lexical path order!), and how `tests/test_build.py` handles
     multiple plugins.

## Rules

- Edit NOTHING in the repository except your report file. No commits, pushes, or GitHub credentials (`gh` forbidden).
- Clone upstream only into `/tmp`, and move temporary trees to macOS Trash after finishing. Use `python3 -B`.
- Leave `.vscode/` untouched.

## Output

Write `.trellis/tasks/11-29-gemini-decision-api/research/upstream-v026-and-plugin-architecture.md` with sections:
1. Existing `decision` / `systemone` references in v0.2.26
2. `POST /v1/systemone` end-to-end architecture (reusable patterns)
3. `/v1beta` and `/antigravity/v1beta` architecture & exact reusable hooks
4. Upstream PR #7922 & Issue #7929 findings (unauthenticated public data)
5. Cross-plugin patch overlap & conflict check (with codex-candy-eval, gemini-signature-rectifier, sub2api-quota-extension)
6. New plugin layout & design options / open decisions for the user

Cite exact file:line anchors and symbol signatures. Then `hc send t1t1` a 3-line summary with the report path.
