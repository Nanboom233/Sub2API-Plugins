# User Live Review & Slimdown Ledger (`sub2api-mistral-provider`)

> Status: **Collecting user findings item-by-item (NO code/patch edits until user finishes reviewing and approves execution).**
> Persisted in `{TASK_DIR}/research/` per `.trellis/workflow.md`.
> Scope to fix together once complete: plugin patches (`0001..0006`), plugin tests (`tests/`), and task docs (`.trellis/tasks/12-02-mistral-vibe-acp-plugin/{prd.md,design.md,implement.md}`).

## Item #1 — `0001` `mistral.go:321-326` Junk Constants

```go
mistralDefaultTestModel    = "mistral-small-latest"
mistralDeepSeekFlashModel  = "deepseek-v4-1-flash-1017"
mistralRateLimitSharedKey  = "mistral:shared"
mistralRateLimitVibeKey    = "mistral:vibe"
mistralRateLimitAPIKey     = "mistral:api"
mistralRateLimitOverageKey = "mistral:overage"
```

### Root-Cause Analysis
1. **`mistralDeepSeekFlashModel = "deepseek-v4-1-flash-1017"`**: Hardcoded single dated third-party model snapshot as a top-level special-case constant (`0001:685,689`). Redundant because `mistralModels` already holds catalog models; checking catalog membership removes this special-case hack.
2. **`mistralDefaultTestModel = "mistral-small-latest"`**: Pointless 2-site alias while raw `"mistral-small-latest"` still appears in `mistral.go:748,792` and `mistralModels`. `providerProfiles[PlatformMistral].DefaultTestModel` is already Sub2API's standard place.
3. **`mistralRateLimitSharedKey / VibeKey / APIKey / OverageKey`**: Split/inconsistent representation (`classifyMistralUpstreamError` uses bare strings `"vibe"`/`"api"`/`"overage"`/`"shared"` and `handleMistralUpstreamError` concatenates `"mistral:" + Scope` instead of using these constants). Adjacent `defaultMistralMode` / `mistralModePayG` duplicate `mistralModeVibeHTTP` / `AccountModePayG`. Also flags the deeper over-engineering of stuffing 4 fake `mistral:*` keys into `model_rate_limits`.

## Item #2 — `0001` `mistral.go:329-355` `mistralWalletSpec` / `mistralWalletSpecs`

- Self-invented bloat (not modeled after upstream Sub2API or `sub2api-quota-extension`).
- `RateLimitKey` (`0001:331,341,349`) is 100% dead write-only code (zero reads anywhere).
- Still forces `if spec.Name == "vibe" ... else ...` in `queryMistralQuota` (`0005:1081-1094`) and still duplicates all 8 key names in `MistralManagedExtraKeys` (`0005:765-769`).
- Fix: Delete `mistralWalletSpec` / `mistralWalletSpecs`; use simple direct local logic.

## Item #3 — `0001` `isOfficialMistralAPIHost` & `0006` `OFFICIAL_MISTRAL_HOSTS` / `isOfficialMistralBaseUrl`

- Generic multi-protocol form exposes `base_url` (default `https://api.mistral.ai/v1`), but we never exposed any EU/US regional host options anywhere in UI or `platformCatalog.builtin.json`.
- `0001` `upstream_models.go:1348` breaks out of a 1-line-per-provider `switch host` just to call `isOfficialMistralAPIHost`.
- `0006` `credentialsBuilder.ts:624-644` duplicates the 3-host set + 21 lines of manual URL slicing instead of reusing upstream `officialAccountAPISupported(account, mode)` (`L601`).
- Fix: Delete `isOfficialMistralAPIHost`, `OFFICIAL_MISTRAL_HOSTS`, and `isOfficialMistralBaseUrl`; use 1-line `case "api.mistral.ai":` in `upstream_models.go` and reuse upstream `officialAccountAPISupported`.

## Item #4 — `0001` `mistral.go` `mistralPolicy` / `mistralModelSpec` / `mistralModels` / 71-line `mistralModelSpecFor` Prefix-Guessing `switch`

- `mistralPolicy` (`L396-399`) + `mistralAccountMode` + `mistralLaneState`: ceremonial stacked micro-structs just to pass `account_mode` and `allow_api_fallback`.
- `mistralModelSpec` (`L401-408`) + `coerceThinking` (40 L) + `mistralModels` (154 L) + `mistralModelSpecFor` (71 L, 52 lines of hardcoded year-prefix guessing `mistral-large-24/25`, `mistral-medium-23/24/25/26`, `mistral-small-24/25/26`, `zai-glm-`) = ~270 lines of brittle parallel database duplicating capabilities and pricing.
- Fix: Delete `mistralPolicy`, `mistralModelSpec`, the 71-line year-prefix `switch`, and the parallel 50-model struct table; follow upstream `BillingService` + `PricingService` + sensible defaults.

## Item #5 — `0003` `egress.go:70-235` & `0004:1210-1242` Over-Wrapped Secret Redaction

- Six layers of wrappers stacked on top of upstream `logredact.RedactText`: `RedactSecretsWithKeys` (36 L with manual `url.UserPassword` heuristics) -> `RedactSecrets` (1 L shell) -> `SanitizeErrorText` -> `sanitizeEgressError` + parallel `egressSecrets` / `collectMistralAccountSecrets` / `scrubMistralClientError` / `scrubMistralTurnError`.
- Adjacent `0003:131-186`: 5 micro-wrappers (56 L) just to read `error.code` and `error.message`.
- Fix: Collapse into 1 minimal direct helper on top of `logredact.RedactText`.

## Item #6 — Systemic Architecture Failure: Error Handling, Parsing/JSON, and Redaction

- **Error handling**: 25 scattered functions across 6 files; 3 separate parsers for the same Mistral error JSON; 4 incompatible error shapes; 3 ad-hoc HTTP error writers. -> Unify into ONE error parser/type + ONE gateway error writer.
- **Parsing/JSON**: 30+ functions randomly mixing `encoding/json`, `gjson`, `sjson`, `json.RawMessage`, `map[string]any`, and custom `DecodeJSON`/`CanonicalJSON` (`buildMistralHTTPPayload` 475 L, `buildMistralACPRequest` 340 L). -> Clean typed Go structs (`encoding/json`) at clean boundaries.
- **Redaction**: Two divergent multi-layer pipelines (`egress.go` vs `mistral_acp.go`) fighting upstream `logredact.RedactText`. -> Single unified helper.

## Item #7 — `0003` `egress.go:278-491` `serveEgress` (214-Line Hand-Rolled Reverse Proxy)

- Reinvents Go stdlib `http.ServeMux` routing + `net/http/httputil.ReverseProxy` (`FlushInterval: -1`, hop-by-hop headers, header cloning, `ModifyResponse`, `ErrorHandler`).
- Dead leftover `EnableFullDuplex()` (`L330`) right before `io.ReadAll(r.Body)` (`L342`) which reads the whole body before writing any response header.
- Hand-rolled `NewSSEReader` + frame write/flush loop + manual `recover()`/`panic(http.ErrAbortHandler)`.
- Fix: Replace with stdlib `http.ServeMux` + `httputil.ReverseProxy` + lightweight tap reader.

## Item #8 — `0003` `runtime.go` & `mcp_bridge.go` Useless Mirror DTO Structs

- 73 custom types invented (`45` in `internal/pkg/mistralacp` + `28` in `internal/service/mistral*.go`).
- Artificial `internal/pkg/mistralacp` boundary forced parallel mirror copies of Sub2API's native `service` types (`TokenUsage` vs `OpenAIUsage`, `AttemptObservation` vs `OpsUpstreamErrorEvent`/`OpenAIForwardResult`, `HTTPUpstream`, `LogField`, `UpstreamTarget`, `TurnRequest` 18 fields, `TurnResume`, `TurnResult`, `Event`, `EventSink`, `ToolDefinition`/`ToolCall`/`ToolResult`/`FrozenToolBatch`), causing ~600 lines of double-translation glue in `mistral_acp.go`.
- Fix: Follow other Sub2API providers — move ACP runtime orchestration directly into `internal/service` reusing native Sub2API types directly.

## Item #9 — Project Spec Rule Recorded: `NO BREAKING CHANGES TOWARDS Sub2API`

- Recorded in `.trellis/spec/backend/quality-guidelines.md` (`### No Breaking Changes Towards Sub2API`) and `.trellis/spec/backend/index.md` (Pre-Development Checklist #11).
- `trellis-research` full audit of all 58 modified upstream files persisted to `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/sub2api-breaking-changes-audit-part{1,2}.md`:
  - **10 Confirmed Violations (MUST REVERT/FIX)**: `account_test_service.go` (`+81/-43`, 3-arg break + `[思考]`/`[回复]` + framing/scrubbing on 9 platforms), `CNProviderQuotaCell.vue` (`+126/-46`, debounce & watcher break on 6 CN platforms), `account.go` (breaks Cline `anthropic` protocol), `billing_service.go` (excludes `deepseek-v4-1-flash-1017` from global `isDeepSeekModel` & 2× peak multiplier), `composite_platform.go` (hijacks `DetectModelPlatform("deepseek-v4-1-flash-1017")` from DeepSeek), `pricing_service.go` (`parsePricingData` injects 52 entries by default), `upstream_models.go` (shared `MaxContextLength int64` drop risk + unconditional capability clobber across all platforms), `account_repo.go` (`BulkUpdate` mutates non-Mistral `NULL` `extra` to `{}` + global `errors.Join(rows.Err(), rows.Close())` + 325L dumped into upstream file), `admin_account.go` (`BulkUpdateAccounts` aborts non-Mistral `account_mode` batches on missing IDs), `useModelWhitelist.ts` (deletes upstream `'codestral-mamba'` from `allModels`).
  - **11 Borderline / Over-Intrusive Shared Edits**: `openai_model_mapping.go`, `scheduler_cache.go`, `openai_gateway_cc_pipeline.go`, `openai_gateway_chat_completions.go`, `openai_gateway_forward.go`, `openai_gateway_messages.go`, `openai_ws_http_bridge.go`, `openai_gateway_service.go`, `openai_plugin_transport.go`, `cnProviders.ts`, `credentialsBuilder.ts`.
  - **37 Clean Additive Files** (26 prod + all 11 upstream test files strictly platform-enumeration only).

## Item #10 — `0004` `mistral_acp.go:378-423` Pointless & Test-Only Production Wrappers (`mistralACPLog`, `mistralACPFinishReason`, `normalizeMistralACPRequest`)

### Root-Cause Analysis
1. **`mistralACPLog` (`0004:378-391`)**:
   - Completely pointless wrapper around `logger.L()`: `internal/pkg/logger` already lives in `internal/pkg`, so `LogField`, `ManagerOptions.Log`, `m.log(...)`, and `mistralACPLog` should never have existed at all. Worse, `mistral_acp.go:1386` (already inside `internal/service` with `logger`/`zap` imported!) packs fields into `mistralacp.LogField{}` only for `mistralACPLog` to unpack them into `zap.Any` and call `logger.L()`.
2. **`mistralACPFinishReason` (`0004:393-415`)**:
   - Single production call site (`0004:1384`, always passing `&turnResult`, never `nil`), yet wraps a pointer + `nil` check only to satisfy a unit test (`test_mistral_service_test.go:254`). Its reverse scan of `turnResult.Attempts` only exists because `AttemptObservation` + `TurnResult` mirror DTOs split `StopReason` and `FinishReason`.
3. **`normalizeMistralACPRequest` (`0004:417-423`)**:
   - **Zero production callers** across all 6 patches (`0` hits in production; only 11 old call sites in `tests/test_mistral_service_test.go`). Dead test-only compatibility wrapper sitting inside production patch `0004`.

### Planned Fix (pending full review)
- Delete `mistralACPLog`, `mistralacp.LogField`, `ManagerOptions.Log`, and `m.log` — call `logger.L()` directly.
- Delete `normalizeMistralACPRequest` completely from production code (update tests to call the real entry).
- Inline/simplify `finish_reason` mapping once ACP DTO wrappers are removed.

## Item #11 — Mixed Chinese/English Comments Across Patches & Tests

### Exact Evidence
- **Sibling plugin convention across this repo**: `gemini-decisions` (89 EN / 3 CJK), `gemini-signature-rectifier` (8 EN / 0 CJK), `sub2api-quota-extension` (8 EN / 0 CJK), `codex-candy-eval` (236 EN / 1 CJK) → **English-only code comments**.
- **Our plugin mixed English & Chinese**:
  - `0004-gateway-forwarding.patch`: 71 EN + **4 CJK** (`openai_gateway_cc_pipeline.go` L3307-3309, L3403; plus hardcoded Chinese `"[思考] "`/`"[回复] "` UI strings in `account_test_service.go`).
  - `0005-quota-account-policy.patch`: 41 EN + **9 CJK** (`account_repo.go` L9-10, L19, L28-30, L439; `admin_account.go` L635; `cn_provider_quota_service.go` L730).
  - `0006-admin-ui.patch`: 6 EN + **5 CJK** (`cnProviders.ts` L23-24; `CNProviderQuotaCell.vue` L112, L176-177).
  - `tests/test_mistral_acp_runtime_test.go`: 91 EN + **25 CJK**.
  - `tests/test_mistral_service_test.go`: 91 EN + **36 CJK**.

### Planned Fix (pending full review)
- Unify ALL added comments across every patch (`0001..0006`) and every plugin test file (`tests/*`) to **100% concise English** (matching all 4 sibling plugins in this repo; zero CJK comments anywhere in added lines; keep `zh` locale i18n strings only in `locales/zh/`).
- Add a check gate (`0` CJK comment lines in added patch/test lines) before sign-off.

## Item #12 — `0005` `model_rate_limit.go:1207-1209,1222-1224` Unnecessary `if a == nil` Guards & Patch Minimization Principle

### Root-Cause Analysis
- Added two standalone `if a == nil { return false / return 0 }` blocks at the top of upstream `isModelRateLimitedWithContext` and `GetModelRateLimitRemainingTimeWithContext` (`+6` unnecessary lines in a shared upstream file, also subtly changing nil-receiver behavior vs upstream).
- Violates the **minimal-patch principle** across modified upstream files (also seen in `openai_gateway_forward.go`, `openai_gateway_cc_pipeline.go`, `openai_plugin_transport.go`, `openai_gateway_service.go`, `account_repo.go`, `admin_account.go`).

### Planned Fix (pending full review)
- Remove both `if a == nil` blocks from `model_rate_limit.go` (keep only the minimal `if a.Platform == PlatformMistral` hook).
- Enforce the minimal-patch principle across ALL modified upstream files: keep every upstream diff strictly minimal (1–3 line hook delegating to Mistral-owned new files; zero unrelated defensive guards, zero shared-path refactors, zero Mistral business logic pasted into upstream files).

## Item #13 — `0006` `CNProviderQuotaCell.vue` (`+126/-46`) Violates Minimal-Patch Principle (and Breaks 6 Existing CN Platforms)

### Root-Cause Analysis
- Rewrites 46 lines of upstream's 212-line shared `CNProviderQuotaCell.vue` component (adding `connectionKey`, `autoProbeKey`, `snapshotKey`, rewriting `snapshotData`, `handleProbe`, and both watchers) AND modifies `frontend/src/api/admin/cnProviders.ts`.
- Violates both minimal-patch principle and `NO BREAKING CHANGES TOWARDS Sub2API` (corroborates `sub2api-breaking-changes-audit-part{1,2}.md` §1.2).

### Planned Fix (pending full review)
- Revert `CNProviderQuotaCell.vue` and `frontend/src/api/admin/cnProviders.ts` completely (**`0` edits**).
- Create a clean, small standalone `frontend/src/components/account/MistralQuotaCell.vue` mounted via a 1-line `v-if="account.platform === 'mistral'"` branch in `AccountUsageCell.vue` (verified zero overlap with `sub2api-quota-extension`).
