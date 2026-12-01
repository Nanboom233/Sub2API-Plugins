# Worker task 2: Anti-bloat fact verification in pristine Sub2API v0.2.26 (READ-ONLY on repo)

Callback terminal: t1t1. Only you run `hc send t1t1`; your subagents must never run `hc send`.

The user chose **Option A** (native `POST /v1beta/decisions` on Gemini API Key / custom relay accounts only; no
Vertex, no Code Assist, no OAuth, no `/antigravity/v1beta/decisions`, no OpenAI `/v1/decisions` or System One
bridge) AND explicitly asked us to **cut every redundant fallback and bloat**!

Verify these 5 exact factual questions on pristine `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`, public
unauthenticated shallow clone in `/tmp`, clean up to Trash afterwards):

1. **Pricing reality (`pricing_service.go` + `billing_service.go` + `gateway_usage_billing.go`)**:
   - Trace `BillingService.GetModelPricing("gemini-decision-1")` and `RecordUsage` when `"gemini-decision-1"` is
     NOT in dynamic LiteLLM JSON or bundled `model_pricing.json`.
   - Does `PricingService.GetModelPricing` fuzzy-match a wrong Gemini family price, or return `nil` ->
     `ErrModelPricingUnavailable` -> failed billing, or `$0`? Quote exact file:line!
   - Also check whether bundled `model_pricing.json` has any `gemini-` fallback or how `jev-latest` was added in
     `billing_service.go:797` and whether a 1-line fallback entry is actually REQUIRED for correct billing or
     actually redundant!
2. **`/v1beta` middleware chain (`gateway.go:358-367`, `:31-48`, `:600-700`, `requestmodel.go`)**:
   - For `POST /v1beta/decisions` (model is in JSON body, NOT URL param), trace EVERY middleware in `/v1beta`:
     bodyLimit (what size does `/v1beta` default to?), clientRequestID, opsErrorLogger, endpointNormalization,
     APIKeyAuthWithSubscriptionGoogle, modelAllowlist, fieldConflict, compositeRouting, requireGroup.
   - Which exact middlewares currently fail or silently skip `model` when `:modelAction` is empty, and what is
     the MINIMAL edit to make them work?
3. **Account eligibility & Vertex API-key distinction**:
   - How does `Account` distinguish a Gemini Developer API Key (AI Studio / relay) from:
     (a) Vertex Express API Key (`platform=gemini, type=apikey` with Vertex base URL or flag?),
     (b) Vertex ServiceAccount,
     (c) Gemini OAuth (AI Studio vs Code Assist),
     (d) Antigravity accounts?
   - Quote exact methods/fields on `Account` (`account.go`, `vertex_service_account.go`, `gemini_messages_compat_service.go`).
   - Trace `SelectAccountWithLoadAwareness` (`gateway_scheduling.go`): if a Gemini group has 10 OAuth/Vertex
     accounts and 1 AI Studio API-key account, how can we skip ineligible accounts cleanly WITHOUT adding new DB
     columns, UI toggles, or hitting `maxAccountSwitches` prematurely?
4. **Minimal `ForwardDecisions` reuse vs `ForwardNative` zero-overlap**:
   - Confirm whether adding a new file (e.g. `backend/internal/service/gemini_decisions_service.go`) with
     `(s *GeminiMessagesCompatService) ForwardDecisions(...)` can directly call package-private helpers
     (`validateUpstreamBaseURL`, `checkErrorPolicyInLoop`, `finalErrorPolicy`, `geminiMaxAttemptsPerAccount`,
     `shouldRetryGeminiUpstreamError`, `sleepGeminiBackoff`, `shouldFailoverGeminiUpstreamError`,
     `handleUpstreamTransportError`, `appendOpsUpstreamError`, `writeGoogleError`, `copyFilteredResponseHeaders`,
     etc.) with **ZERO edits to `gemini_messages_compat_service.go`**!
   - Check how `GatewayHandler` handles `/v1beta` vs `/v1/systemone` — can `GeminiV1BetaDecisions` live in a new
     file `backend/internal/handler/gemini_decisions_handler.go` with ZERO or near-zero edits to
     `gemini_v1beta_handler.go`?
   - Check `content_moderation_input.go` and `prompt_snapshot.go`: if untouched, do they error or silently skip
     `/v1beta/decisions`? How many lines are needed if moderation/audit support is kept vs cut?
5. **Model string normalization & upstream URL**:
   - How does `account.GetMappedModel` / `ResolveChannelMappingAndRestrict` / `billing_service` handle
     `"models/gemini-decision-1"` vs `"gemini-decision-1"`?
   - How does `account.GetGeminiBaseURL` handle trailing `/`, trailing `/v1beta`, or custom relay base URLs when
     building `<baseURL>/v1beta/decisions`?

## Output

Write `.trellis/tasks/11-29-gemini-decision-api/research/anti-bloat-seam-verification.md` with exact file:line
quotes and a clear "Keep (required for correctness) vs Cut (redundant bloat)" verdict for each item.
Clean up temp `/tmp` trees to Trash afterwards. Then `hc send t1t1` a 3-line summary with the report path.
