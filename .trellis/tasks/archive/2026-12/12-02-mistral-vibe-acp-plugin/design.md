# Technical Design (v5): `plugins/sub2api-mistral-provider`

> **Amended 2026-12-12**: `research/v5-plan-amendments.md` (A1–A12), `research/v0228-fix-design.md` (`v0.2.28` logic fixes), and `research/v0229-rebase-and-logic-audit.md` (`v0.2.29` approved rebase: B1-1 `loadAccount()`, C1 `admin_account.go` re-anchor, C2 workflow `v0.2.29` + Go `1.27.5`, C3-1 zero-offset `0001`/`0005`/`0006`) override any conflicting text below.
>
> Authoritative references: `research/v0229-rebase-and-logic-audit.md`, `research/v0228-fix-design.md`, `research/v0228-upstream-logic-audit.md`, `research/v0228-rebase-audit.md`, `research/v5-plan-amendments.md`, `research/v5-plan-part{1,2}-*.md`, `research/sub2api-breaking-changes-audit-part{1,2}.md`, `research/decisions-b-d-evidence.md`, `research/user-slimdown-ledger.md`, `research/patch-coexistence-map.md`, `research/acp-parity-and-perf-v320.md`.

## 1. End-to-End Architecture

All inbound HTTP protocols (`/v1/chat/completions`, `/v1/responses`, `/v1/messages`) and the Codex Responses WebSocket bridge enter `OpenAIGatewayService.sendCCUpstreamRequest`, which dispatches `PlatformMistral` via a 3-line early return to `sendMistralCCUpstreamRequest` inside `mistral_http.go`. All Mistral backend code lives directly inside `internal/service` (plus `internal/repository/account_repo_mistral_quota.go`), matching Sub2API's native provider pattern with zero artificial `internal/pkg/mistralacp` mirror DTO boundary.

```mermaid
flowchart TD
    In["Downstream Request (Handler checkSecurityAudit First)"] --> OGW["OpenAIGatewayService (Mistral-Guarded 1-3L Hooks)"]
    OGW --> Dispatch["sendMistralCCUpstreamRequest (mistral_http.go)"]

    Dispatch -- "vibe_http (Default)" --> HTTP["sendMistralHTTPChat\nVibe 3.2.0 Headers + metadata + 8-Image Prune\n+ ThinkChunk + Hybrid mistralCCResponseNormalizer"]
    HTTP -- "HTTP/1.1 via HTTPUpstream.Do" --> Upstream["Mistral API"]

    Dispatch -- "vibe_acp (Official Agent)" --> ACP["forwardViaMistralACP (mistral_acp.go)\nDirect *Account / OpenAIUsage / OpsUpstreamErrorEvent / logger.L()"]
    ACP --> Pool["mistralACPManager (mistral_acp_runtime.go + mistral_acp_mcp.go)\n3 Disjoint Leaf Locks + 1-Session Worker + 30s Parked MCP\n+ Pinned v3.2.0 Provisioner & Alpine GLIBC (mistral_acp_install.go)"]
    Pool -- "Local Capability HTTP" --> Egress["mistral_acp_egress.go\nhttp.ServeMux + httputil.ReverseProxy (FlushInterval: -1)\n+ sjson Dead-Tool Filter + 35L Tap Reader + Fast 400 Break"]
    Egress -- "HTTP/1.1 via HTTPUpstream.Do" --> Upstream

    Dispatch -- "payg / Pre-Commit or Cooled-Down API Fallback" --> PAYG["Strip Vibe Attribution -> laneAPIHTTP"]
    PAYG --> Upstream
```

---

## 2. File Ownership & Cohesive Boundaries (14 New Files, Zero Mirror DTOs)

| File | Layer | Responsibility |
| --- | --- | --- |
| `backend/internal/service/mistral.go` | `service` | Constants, `DefaultMistralModelIDs()` (only model-ID export), one `isMistralModel` prefix list, `mistralFallbackPricing` (live LiteLLM `mistral/<model>` then compact static map), metadata-driven thinking/reasoning rules via `GetUpstreamModelMetadata`, `openAIUpstreamRetryKey`, single `mistralUpstreamError` + `parseMistralError` + `mistralErrorResponse`, single `redactMistralText`, wallet/lane resolution, rate-limit handler |
| `backend/internal/service/mistral_http.go` | `service` | Typed `mistralChatReq` structs (`encoding/json` + unknown-field map), Vibe 3.2.0 / PayG payload normalizer, `sendMistralHTTPChat`, `sendMistralCCUpstreamRequest`, `doMistralAccountTestUpstream`, `processMistralTestStream`, hybrid `mistralCCResponseNormalizer`, Codex WS bridge helpers (`doMistralWSBridgeRequest` + `mistralChatResponsesBody`) |
| `backend/internal/service/mistral_acp.go` | `service` | Gateway adapter (`forwardViaMistralACP`, `testMistralConnection`, `beginMistralForward`/`finalizeMistralForward`, `closeMistralRuntime`, image fetch, direct SSE `*http.Response` pipe using native `OpenAIUsage`, `OpsUpstreamErrorEvent`, `OpenAIForwardResult`) |
| `backend/internal/service/mistral_acp_runtime.go` | `service` | `mistralACPManager`, 3 disjoint non-nested leaf locks (`mu`, `worker.mu`, `sess.mu`), 1-session-per-worker JSON-RPC lifecycle, `30s` demand-evictable parked continuation (without `staleTokenMatch`), single-active hashed `0600` profile, direct `logger.L()` |
| `backend/internal/service/mistral_acp_egress.go` | `service` | Go 1.22+ `http.ServeMux` + stdlib `httputil.ReverseProxy` (`Rewrite`, `FlushInterval: -1`, `Transport` wrapping `HTTPUpstream.Do`, `ModifyResponse` with ~35 L `mistralEgressTapReader`, `ErrorHandler`), surgical `tools`/`tool_choice` filter, `/v1/models/{id}` card from account metadata or safe defaults |
| `backend/internal/service/mistral_acp_mcp.go` | `service` | Shared-gate `/mcp/{cap}` HTTP handler, `_mcp_naming` codec, `60 ms` quiet / `150 ms` deadline parallel tool batching, `nextBatch` rotation on resume |
| `backend/internal/service/mistral_acp_install.go` | `service` | Pinned `mistralVibeVersion = "3.2.0"` GitHub downloader, HTTPS-only redirects, safe archive extraction, `builtins/vibe` cleanup in stage, `--version` smoke, Alpine private GLIBC (single `os.OpenRoot` + 64 MiB aggregate budget), older `v*` cleanup |
| `backend/internal/service/mistral_acp_proc_unix.go` | `service` | Unix `Setpgid` process-group launch/kill (`//go:build !windows`) |
| `backend/internal/service/mistral_acp_proc_windows.go` | `service` | Windows `CREATE_SUSPENDED` + Job Object + sorted env block (`//go:build windows`) |
| `backend/internal/service/mistral_usage.go` | `service` | Concurrent `api.mistral.ai` Beta Billing probe (`cnValidateProbeURL`), `MistralManagedExtraKeys`, `MistralQuotaConnectionKey`, COW `StripMistralManagedExtra` / `StripMistralModelRateLimits`, policy validation |
| `backend/internal/repository/account_repo_mistral_quota.go` | `repository` | `mergeLockedMistralExtra`, `UpdateMistralQuotaSnapshot` (`FOR SHARE` + `FOR NO KEY UPDATE` + monotonic `RFC3339Nano` CAS + unconditional outbox matching upstream `UpdateUpstreamBillingProbeSnapshot`), `ClearMistralQuotaState`, precomputed-array scalar-safe `mistralQuotaCleanupSQL` (`jsonb_typeof(...) = 'object'`), `wrapMistralBulkExtra`, `projectMistralSchedulerMetadata` |
| `frontend/src/components/account/MistralQuotaCell.vue` | Vue SFC | Standalone Mistral `Vibe`/`API` budget cell (module-local 5m debounce + 15m `401`/`403`/`404` backoff map, 4 stale-reply guards, strict TS `isMistralWindow` type predicate with zero `any`/`as string`) |
| `frontend/src/components/account/MistralAccountFields.vue` | Vue SFC | Single `allow_api_fallback` `<Toggle>` (component only, no exports) |
| `frontend/src/components/account/mistralAccount.ts` | TS | `applyMistralExtra` helper used by Create/Edit modals |

---

## 3. Unified Cross-Cutting Systems

1. **Single Error System (`mistral.go`)**:
   - `mistralUpstreamError` + `parseMistralError(status, headers, body, account, extraSecrets...)` + `mistralErrorResponse(status, errType, message)` own ALL Mistral upstream error parsing, code-to-scope classification (`2304`→`vibe`, `2303/2314`→`api`, `2300/2308`→`overage`, `2302/2309-2313/403 2305-2307`→`shared`, `429 3505/3801`→`capacity`), and JSON error response construction across HTTP, ACP, egress, WS bridge, tests, and rate limiting.
2. **Single Redaction System (`mistral.go`)**:
   - `redactMistralText(account, msg, extraSecrets...)` performs longest-first replacement of explicit secrets (`SensitiveCredentialKeys`, sensitive header overrides, proxy credentials, worker token/home) and delegates directly to `SanitizeUpstreamErrorMessage` + `logredact.RedactText` + bearer regex + 512-rune cap.
3. **Typed JSON Boundaries (`mistral_http.go`)**:
   - Decode incoming Chat Completions payloads once into typed Go structs + unknown top-level raw map (`encoding/json`), eliminating random `gjson`/`sjson`/`DecodeJSON`/`CanonicalJSON`/`any` churn. Keep `sjson` solely for the tiny surgical `tools`/`tool_choice` strip in `mistral_acp_egress.go` so `vibe-acp`'s `messages` and `metadata` bytes stay untouched.
4. **Stdlib Egress (`mistral_acp_egress.go`)**:
   - `http.ServeMux` (`GET /w/{cap}/v1/models/{id}`, `POST /w/{cap}/v1/chat/completions`, `POST /mcp/{cap}`, `/` fallback) + `httputil.ReverseProxy` (`FlushInterval: -1`, `Rewrite`, `Transport` delegating to `HTTPUpstream.Do`, `ModifyResponse`, `ErrorHandler`) + ~35 L `mistralEgressTapReader`. Zero dead `EnableFullDuplex()`, zero hand-rolled hop-by-hop/header/flush/panic loops, zero duplicate `SSEReader`.

---

## 4. Zero-Breaking-Change Upstream Hook Contract (`d >= 4` Verified)

- **Zero Edits (`0` lines)**: `CNProviderQuotaCell.vue`, `api/admin/cnProviders.ts`, `pricing_service.go`, `openai_model_mapping.go`.
- **Minimal Strictly-Scoped Hooks**:
  - `account.go`: `if a.Platform == PlatformMistral { break }` inside `case APIProtocolAnthropic:` (`+3/-0`, `PlatformCline` untouched).
  - `billing_service.go`: `isDeepSeekModel`, `initFallbackPricing`, and `getModelPricingAtOnce` untouched; keep `s.mistralFallbackPricing(modelLower)` at `v0.2.28` L1235 (before Ollama Cloud L1458, `d = 11` from `gemini-decisions`) paired with `isMistralModel` rejecting names with `":"` unless starting with `"ft:"` (so official `mistral-large-3*`/`ft:mistral-*` resolve via Mistral while Ollama Cloud `:tag` names reach L1458/pricing gates), plus 3-line hooks in `HasIdentifiedTokenPricing` (L1634) and `HasIdentifiedPositiveTokenPricing` (L1654) reusing `mistralIdentifiedPricing` (`d = 410 / 430`).
  - `config.go`: add exactly `"api.mistral.ai"` to the default URL allowlist.
  - `gateway_handler.go`: `defaultModelIDsForPlatform` case + TypeSafe-style `Models` branch + `compositeAvailableModels` Mistral term; no `writeModelsList` branch.
  - `composite_platform.go`: `case "mistral":` + `case isMistralModel(normalized):` at the **end** of `DetectModelPlatform` (never claiming `deepseek-*`).
  - `upstream_models.go`: `+2/-0` (`case "api.mistral.ai": providerID = "mistral"`) only; `upstreamModelCapabilityEntry` and `extractUpstreamModelCatalog` untouched.
  - `account_test_service.go`: `+3/-0` (`if account.Platform == PlatformMistral { return s.testMistralConnection(...) }`) only; `processOpenAIChatCompletionsStream` untouched.
  - `openai_gateway_cc_pipeline.go`, `openai_plugin_transport.go`, `openai_ws_http_bridge.go`, `openai_gateway_{chat_completions,forward,messages}.go`: strictly guarded `if account != nil && account.Platform == PlatformMistral` hooks delegating to helpers in `mistral_http.go` / `mistral_acp.go` (`ForwardAsChatCompletions` keeps its unnamed return list).
  - `openai_gateway_service.go`: ONE struct field + 1-line `closeMistralRuntime()` call.
  - `openai_upstream_connection_reset.go`: insert-only (`+4/-0`) retry cap keyed by `openAIUpstreamRetryKey` (type in `mistral.go`).
  - `account_repo.go`: minimal hooks delegating to `account_repo_mistral_quota.go`; `rows.Err()` untouched for non-Mistral; `BulkUpdate` emits `ELSE extra` when `len(updates.Extra) == 0` so non-Mistral `NULL` `extra` rows stay `NULL`.
  - `scheduler_cache.go`: call `projectMistralSchedulerMetadata(&metadata, account)` inside `buildSchedulerMetadataAccount` (`L1575`, `d > 165` from `quota`); `filterSchedulerCredentials`/`filterSchedulerExtra` untouched.
  - `admin_account.go`: `BulkUpdateAccounts` iterates `cachedTargets` skipping non-Mistral (never returning `ErrAccountNotFound` for missing non-Mistral IDs); `UpdateAccount` guards Mistral snapshots/strips behind `if account.Platform == PlatformMistral`; `UpdateAccountExtra` reuses `v0.2.29`'s memoized `loadAccount()` helper for `allow_api_fallback` validation.
  - `model_rate_limit.go`: inline `if a != nil && a.Platform == PlatformMistral` (zero standalone `if a == nil` blocks), plus `activeModelRateLimitDiagnostic` (L95) calling `a.mistralRateLimitDiagnostic(time.Now())` and appending `mistralUpstreamLimitReason`/`mistralBudgetExhaustedReason` to `modelRateLimitDiagnosticReasonPrefixes` (L133).
  - `AccountUsageCell.vue`: mount `<MistralQuotaCell v-else-if="account.platform === 'mistral'" :account="account" />` after `L542` (`d = 145`) and import after `L802` (`d = 12`) only; `showUsageWindows` (`L879`) untouched.
  - `credentialsBuilder.ts`: `+4` mode labels + `+3` Mistral branch in exported `cnQuotaCellVisible` reusing private `officialAccountAPISupported(account, mode)`; keep `accountChatBaseUrl` private.
  - `useModelWhitelist.ts`: retain all 10 upstream entries including `'codestral-mamba'`, strictly append Mistral-owned IDs + `mistralPresetMappings`.
