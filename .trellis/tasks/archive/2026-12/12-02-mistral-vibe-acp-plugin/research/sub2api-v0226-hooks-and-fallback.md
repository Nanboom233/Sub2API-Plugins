# Research: `dsh-mistral-vibe` Fallback Mechanics & `Wei-Shaw/sub2api v0.2.26` Gateway/Cooldown/UI Hooks

- **Date**: 2026-12-02
- **Scope**: External primary source inspection via read-only subagent (`meltartica/dsh-mistral-vibe` `lib/index.js` & `lib/client.js`, `Wei-Shaw/sub2api v0.2.26` `openai_gateway_*.go`, `cline.go`, `ratelimit_cline.go`, `ratelimit_service.go`, `platformCatalog.*`, `credentialsBuilder.ts`, `CreateAccountModal.vue`, `EditAccountModal.vue`).

---

## 1. Vibe-to-API Quota Fallback & `/v1/billing/budget` Details (`meltartica/dsh-mistral-vibe`)

### 1.1 Single-Key vs Dual-Key Fallback After `402 billing_vibe_budget_exhausted`
- **Post-2026-12-01 single-key behavior (`lib/index.js` L178–184)**:
  - On official Mistral hosts (`api.mistral.ai`), sending `metadata.call_source = "vibe_code"` bills `vibe_budget`; **omitting `metadata` completely bills `api_budget` on the exact same key**.
  - Sending an empty `call_source` returns HTTP `422` (L201).
- **Why `dsh-mistral-vibe` also supports `studioApiKey` (`lib/index.js` L2546–2552, L2981–3012)**:
  - In `dsh-mistral-vibe`, on `402 billing_vibe_budget_exhausted`, `stream()` retries using `studioKey()` (`settings.studioApiKey` → `MISTRAL_STUDIO_API_KEY` → fallback `apiKey()`) without rebuilding `payload` (so `metadata.call_source: "vibe_code"` remained attached; a Studio key still billed `api_budget` with that payload, whereas a Vibe key returned `402` if `metadata.call_source: "vibe_code"` stayed attached).
  - **Design decision for Sub2API (Confirmed by User — `fallback_api_key` Removed)**:
    - Stripping `metadata.call_source` when falling back to the API lane allows the account's **single Mistral `api_key`** to use `vibe_budget` first and `api_budget` second (`allow_api_fallback` boolean toggle only).
    - Separate Studio keys from another organization/account use Sub2API's native **Group multi-account priority failover** (`Priority = 1` Vibe account + `Priority = 2` `payg` account), requiring zero secondary secret fields (`account_credentials_redact.go` untouched).

### 1.2 `GET /v1/billing/budget` Exact Headers & `403` Behavior
- **Request (`fetchBudgets`, `lib/index.js` L4092–4109 & official `docs.mistral.ai/openapi.yaml`)**:
  - URL: `GET https://api.mistral.ai/v1/billing/budget`
  - Headers: `dsh-mistral-vibe` and `Classic298/mistral-gateway` send `Authorization: Bearer <key>`, `Accept: application/json` on `api.mistral.ai`, whereas official OpenAPI `DashboardContextAuth` names `x-api-key`. Send `Authorization: Bearer <key>` first and retry once with `x-api-key: <key>` only on HTTP `401` before classifying an authentication error.
- **Permission error**: Keys without `see_org_inference_usage` receive HTTP `403` (`QuotaPill` surfaces `"This key cannot read the allowance (it needs see_org_inference_usage)."`). Any budget probe must treat `403` as "quota visibility unavailable" (debounced for `15m`), never as an unusable inference key.

### 1.3 Mistral `/v1/chat/completions` Sanitization Checklist (`lib/index.js` L1985–2413, L2815–3309)
- Merge leading `system`/`developer` into one `system` message; convert mid-turn `system`/`developer` to `user`.
- Strict per-role field whitelist (`role`/`content`/`tool_calls` for `assistant`, `role`/`tool_call_id`/`content` for `tool`, `role`/`content` for `system`/`user`).
- Strip `["reasoning_content", "reasoning", "cache_control", "provider_metadata"]` from messages and `tool_calls`.
- Normalize tool call IDs to 9-char alphanumeric (`"c"` + 8 base36 chars) if needed by strict Mistral validation, repair orphan `tool` / unanswered `tool_calls`.
- Map `reasoning_effort: "off"` → `"none"` (or omit on non-reasoning models); replay reasoning history as `{ type: "thinking", thinking: [{ type: "text", text }] }` inside assistant `content` only for reasoning-capable models.
- Normalize streamed/non-streamed `content` part arrays (`thinking` + `text`) into standard `reasoning_content` + string `content`.

---

## 2. `Wei-Shaw/sub2api v0.2.26` Native Hooks for Clean Integration

### 2.1 Multi-Protocol Forwarding Entrypoints in `OpenAIGatewayService`
`OpenAIGatewayService` (`domain.UsesOpenAIGateway(platform)`) dispatches all multi-protocol API-key platforms through three methods:
1. **`Forward`** (`/v1/responses`, `openai_gateway_forward.go`) → switches on `resolveUpstreamProtocolFor(ctx, account, inbound, routingModel)` between `APIProtocolAnthropic`, `APIProtocolChatCompletions` (`forwardResponsesViaRawChatCompletions` → `sendCCUpstreamRequest`), and `APIProtocolResponses` (`buildUpstreamRequest`).
2. **`ForwardAsChatCompletions`** (`/v1/chat/completions`, `openai_gateway_chat_completions.go`) → `forwardAsRawChatCompletions` (`openai_gateway_chat_completions_raw.go`) → `sendCCUpstreamRequest` (`openai_gateway_cc_pipeline.go`), with response SSE/JSON hooks (`applyRawChatCompletionsReasoningCompatSSELine` / `Response`).
3. **`ForwardAsAnthropic`** (`/v1/messages`, `openai_gateway_messages.go`) → `forwardAnthropicViaRawChatCompletions` (`openai_gateway_messages_chat_fallback.go`) or `AnthropicToResponsesWithOptions` → `buildUpstreamRequest`.

- **Cleanest interception & helper reuse boundary (`v0.2.26` verified)**:
  - Rely on `ProviderProfile` (`RoutesProtocolByInbound() == true`, `vibe_http` supporting only `APIProtocolChatCompletions`) so `OpenAIGatewayService` automatically bridges `/v1/responses` → `forwardResponsesViaRawChatCompletions` and `/v1/messages` → `forwardAnthropicViaRawChatCompletions` without bespoke Mistral conversion wrappers.
  - Note: `forwardAsRawChatCompletionsWithStartTime` (`openai_gateway_chat_completions_raw.go`) unconditionally calls `ensureOpenAIChatStreamUsage(upstreamBody)` (`stream_options.include_usage = true`) when `clientStream` is true; run `sanitizeMistralChatCompletionsPayload` **after** `ensureOpenAIChatStreamUsage` (or skip it for Mistral).
  - Reuse `newUpstreamSSEScanner`, `extractOpenAISSEDataLine`, `isOpenAICompatDoneSentinelLine`, `IsResponseCommitted(c)` / `openAIForwardMayFailover`, and `internal/pkg/apicompat` converters (`AnthropicToChatCompletionsRequest`, `ResponsesToChatCompletionsRequestWithOptions`, `ChatCompletionsChunkToResponsesEvents`, `ChatCompletionsChunkToAnthropicEvents`, `ChatChunkToSSE`). Keep Mistral's array-chunk `thinking` normalizer separate from `normalizeOllamaCloudChatCompletions*` (which handles only string fields).

### 2.2 Native Dual-Wallet Cooldown Precedent (`cline.go` + `ratelimit_cline.go` + `ratelimit_service.go`)
Sub2API `v0.2.26` already has a complete, Redis-synced dual-wallet cooldown mechanism on a single API key account:
- `cline.go` defines wallet keys `clinePassRateLimitKey = "cline:pass"` and `clineCreditsRateLimitKey = "cline:credits"`.
- In `ratelimit_service.go` (`HandleUpstreamError`): `if account.IsCline()` intercepts `402`, `403`, `429` and **always returns `shouldDisable = false`** so `402` never triggers `handleAuthError` (which would permanently set `account.Status = "error"`).
- `ratelimit_cline.go` persists per-wallet cooldowns via `setAccountModelRateLimitSnapshot(account, scope, until, reason, now)` and `s.accountRepo.SetModelRateLimit(ctx, account.ID, scope, until, reason)`.
- During scheduling (`openai_gateway_scheduling.go`), `account.IsSchedulableForModelWithContext` checks model/wallet rate limits!
- **Direct reuse & required extensions for Mistral**:
  - Define two wallet rate-limit scopes: `"mistral:vibe"` and `"mistral:api"` (persisted via `SetModelRateLimit`, which `filterSchedulerExtra` already retains in `model_rate_limits`).
  - Wire Mistral's lane-aware **OR** eligibility check into `service/model_rate_limit.go` (`IsSchedulableForModelWithContext` / `modelRateLimitKeysForRequest`) rather than appending both keys to the existing "any active key blocks" loop: when `allow_api_fallback` is **false**, `"mistral:vibe"` blocks scheduling; when `allow_api_fallback` is **true**, scheduling blocks **only** when **both** `"mistral:vibe"` AND `"mistral:api"` are active.
  - Place one-time pre-commit same-key Vibe→API retry in `service/mistral.go` (`*OpenAIGatewayService`, using Sub2API's native `!IsResponseCommitted(c)` guard and immutable request bytes, stripping any caller-supplied `metadata.call_source` on `LaneAPIHTTP`), while `RateLimitService.HandleUpstreamError` records scoped cooldowns with `shouldDisable = false` on `402`.

### 2.3 Frontend `account_mode` Rendering (`CreateAccountModal.vue` & `EditAccountModal.vue`)
- Non-CN multi-protocol platforms (`isGenericMultiProtocolPlatform`) **automatically render** a mode selector (`[data-testid="generic-account-mode"]` / `[data-testid="edit-generic-account-mode"]`) from `platformCatalog.builtin.json` whenever `multi_protocol.modes.length > 1`, using `providerModeLabel(mode, t)` in `credentialsBuilder.ts`!
- Primary `api_key` uses Sub2API's native `SensitiveCredentialKeys` redaction (`account_credentials_redact.go` untouched; no `fallback_api_key` exists).
- **Quota Probe, Repository Proxy Lock, & Native `CNProviderQuotaCell.vue` Reuse (`v0.2.26` verified)**:
  - Upstream `AccountUsageCell.vue` `L543–553` **already** mounts `<CNProviderQuotaCell :account="account" />` (guarded by `cnQuotaCellVisible(account)` in `credentialsBuilder.ts` and bypassed automatically when `quota_script` sets `showUsageWindows` to `false`), which already owns `adminAPI.cnProviders.queryQuota`, `<UsageProgressBar>` loop, `probeGeneration` stale-reply counter, non-mutating `probeData`, and module-scoped `lastAutoProbeAt`! Extending `CNProviderQuotaCell.vue` (`'vibe'`/`'api'` windows, per-tier `payg_enabled`, 15m `403` backoff in `lastAutoProbeAt`) + `cnQuotaCellVisible` eliminates `MistralUsageCell.vue` and requires **zero edits to `AccountUsageCell.vue`**.
  - Dispatch `if account.IsMistral()` at the top of `CNProviderQuotaService.queryUsageForAccount` (before `validateCodingPlanAccount`), and keep `PlatformMistral` out of `cnProviderThresholdCandidates` (`account_scheduling_threshold_eval.go`).
  - In `repository/account_mistral_usage.go`, `UpdateMistralQuotaSnapshot` reuses upstream's existing `lockAndMatchProbeProxyIdentity(txCtx, client, account)` (`account_repo_opencode_go_usage.go`, `FOR SHARE` on `proxies`) alongside `SELECT ... FOR NO KEY UPDATE` on `accounts`, plus `mergeLockedMistralAccountExtra` in `UpdateWithBillingSettings` without touching `lockAndMergeAccountProbeExtra`.
  - Adding `"mistral.ai"` to `upstreamBillingProbeOfficialAPIDomains` (`upstream_billing_probe.go` `L1135–1150`) prevents `/v1/sub2api/billing` probes against official Mistral hosts.
