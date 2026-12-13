# Research: Sub2API `v0.2.28` Verified Fix Design (`sub2api-mistral-provider`)

- **Query**: Source-verified design for selected `v0.2.28` fixes (`A1-1 + A3`, `A2-1`, `A4`, `A5`, `B1–B4`), concise English explanatory comments for `A1–A3`, exact diffs, sibling `d >= 4` spacing, and regression tests.
- **Scope**: internal (`upstream-v0228` `aa5d53fe`, pristine v5.3 tree `<tmp>/.sub2api-v5-build-tmp/wt`, workspace `plugins/sub2api-mistral-provider/`, sibling plugins)
- **Date**: 2026-12-11

---

## 1. A1-1 + A3: Colon-Tag Guard in `isMistralModel` & `billing_service.go` L1235

### Verified Callers of `isMistralModel`

| Caller | File:Line | Role |
|---|---|---|
| `mistralFallbackPricing` (+ A4 `mistralIdentifiedPricing`) | `backend/internal/service/mistral.go:86` | Gates LiteLLM `"mistral/<model>"` lookup & offline family prices |
| `DetectModelPlatform` | `backend/internal/service/composite_platform.go:296` (`v0.2.27`: L207) | Composite platform detection (runs **after** explicit `provider/` switch at L230–256) |
| `TestMistralCatalogPricingAndMetadata` | `tests/test_mistral_service_test.go:262–265` | Unit tests |

### Verified `v0.2.28` Lookup Chain & Exact `billing_service.go` Spacing

- `getModelPricingAt` (`billing_service.go:1688–1710`): for `:tag` models (`normalizePricingModelNameForLookup`, `model_pricing_resolver.go:155–162`), runs Pass 1 (`L1694`, literal `identifiedOnly=true`), Pass 2 (`L1697`, stripped `identifiedOnly=true`, positive rate only), Pass 3 (`L1701`, literal full chain -> `getFallbackPricing` at `L1771`). Non-colon models run Pass 3 directly (`L1709`).
- Upstream `pricing_service.go:1318` already uses `!strings.Contains(lookupCandidates[0], ":")` to protect Ollama Cloud colon-tagged models from OpenAI's `matchOpenAIModel` catch-all.
- **Exact anchor & spacing**: `gemini-decisions` inserts after `L1223` (before `L1224 if isGPTImage26Model(modelLower)`). `L1224–L1231` (8 lines) + `L1232–L1234` (`jev-latest`, 3 lines) leave **`d = 11` unmodified lines (`L1224–L1234`)** before Mistral's hook at **`L1235`** (5 lines between 3-line diff context windows `[1224..1226]` and `[1232..1234]`), while still running **223 lines before** Ollama Cloud's broad `strings.Contains(modelLower, "mistral-large-3")` at **`L1458`**.

### Model-Shape Truth Table (With A1-1 + A3)

| Model Shape | `isMistralModel` | `DetectModelPlatform` | Pricing (`GetModelPricing` / `getFallbackPricing`) |
|---|---|---|---|
| `mistral-large-3`, `mistral-large-3-latest`, `mistral-large-3-2512` | `true` | `(PlatformMistral, true)` | Live LiteLLM `mistral/<model>` or Mistral `$0.70/$2.10` (`$0.07` cache) at L1235; beats L1458 |
| `mistral-large-latest`, `mistral-small-latest`, `devstral-latest`, `codestral-latest`, `pixtral-large-latest`, `magistral-medium-latest` | `true` | `(PlatformMistral, true)` | Live LiteLLM `mistral/<model>` or Mistral family card at L1235 |
| `ft:mistral-small-latest:org:id`, `ft:mistral-large-3:org:id` | `true` (`ft:` trimmed first) | `(PlatformMistral, true)` | Pass 1 & 2 miss -> Pass 3 L1235 -> `$0.15/$0.60` / `$0.70/$2.10` (beats L1458) |
| `mistral/mistral-large-latest` | `true` (after `TrimPrefix("mistral/")`) | `(PlatformMistral, true)` via `case "mistral":` (`L250`) | Live LiteLLM `mistral/mistral-large-latest` or `$0.70/$2.10` |
| `mistral/mistral-large-3:675b` | `false` (after `TrimPrefix("mistral/")`) | `(PlatformMistral, true)` via `case "mistral":` (`L250`, matches `openai/gpt-oss:120b` -> `PlatformOpenAI`) | Pass 2 hits LiteLLM `mistral/mistral-large-3` if present; else Pass 3 `mistralFallbackPricing == nil` -> L1458 `$0.50/$1.50` |
| `ollama/mistral-large-3:675b` | `false` | `("", false)` (falls through `L253` -> `isMistralModel == false`) | Pass 3 L1235 `nil` -> L1458 `$0.50/$1.50` |
| `mistral-large-3:675b` | `false` | `("", false)` -> **fixes A3** (default Mistral account gets `CompositeClaimNone`) | Pass 1 `fallbackPrices["mistral-large-3:675b"]` (`$0.50/$1.50`); direct `getFallbackPricing` -> L1458 (`$0.50/$1.50`) |
| `mistral-large-3:675b-cloud` | `false` | `("", false)` | Pass 1 & 2 miss -> Pass 3 L1235 `nil` -> L1458 `$0.50/$1.50` (`$0.50` cache) |
| `devstral:24b`, `codestral:22b`, `mixtral:8x7b`, `mistral-nemo:12b`, `mistral-small3.2:24b`, `ministral-3:8b` | `false` | `("", false)` | Pass 1–3 miss -> `nil` / `ErrModelPricingUnavailable` (**closes both Ollama pricing-gate bypasses**: `account_ollama_cloud_pricing_gate.go:69`, `openai_gateway_ollama_cloud_pricing_preflight.go:226`) |
| `deepseek-v4-1-flash-1017`, `zai-glm-4.7` | `false` | `(PlatformDeepseek, true)` / `("", false)` | Unaffected (`L1333` DeepSeek / `L1369` GLM) |

### Exact Minimal Code Diffs (`0001-platform-catalog.patch`)

**`backend/internal/service/mistral.go` (L46–56)**:
```go
// isMistralModel reports whether a lower-case model name belongs to a
// Mistral-owned family. Third-party models served by Mistral are excluded.
// Non-fine-tuned colon-tagged names (e.g. Ollama Cloud "mistral-large-3:675b"
// or "devstral:24b") are also excluded so Mistral pricing never hijacks Ollama
// fallback/pricing-gate checks and default Mistral accounts never pollute
// composite pools owned by ollama_cloud.
func isMistralModel(normalized string) bool {
	if strings.HasPrefix(normalized, "ft:") {
		normalized = strings.TrimPrefix(normalized, "ft:")
	} else if strings.Contains(normalized, ":") {
		return false
	}
	for _, prefix := range mistralModelPrefixes {
		if strings.HasPrefix(normalized, prefix) {
			return true
		}
	}
	return false
}
```

**`backend/internal/service/billing_service.go` (L1235, before L1458)**:
```go
	if modelLower == "jev-latest" {
		return s.fallbackPrices["jev-latest"]
	}
	// Run before Ollama Cloud's broad "mistral-large-3" substring match below
	// so official mistral-large-3* and ft:mistral-* IDs resolve via live
	// LiteLLM ("mistral/<model>") or Mistral's offline table, while colon-tagged
	// Ollama IDs fall through because isMistralModel rejects them.
	if pricing := s.mistralFallbackPricing(modelLower); pricing != nil {
		return pricing
	}
```

---

## 2. A2-1: Preserve Client-Visible Response ID on WS HTTP Bridge (`finalizeMistralForward`)

### Source Verification (`v0.2.28`)

1. **`openai_ws_http_bridge.go:723–755` (`resultWithUsage`)**: **CONFIRMED** — `OpenAIForwardResult.OpenAIWSMode` IS unconditionally set to `true` (`L736`), even when `c == nil`. All populated fields: `RequestID` (`responseID`, parsed at `L829–833` from the synthetic `"resp_..."` SSE event), `Usage`, `Model`, `UpstreamModel`, `UpstreamResponseModel`, `UpstreamResponseModelConflict`, `UpstreamResponseServiceTier`, `ServiceTier`, `ReasoningEffort`, `Stream`, `OpenAIWSMode: true`, `UpstreamTerminalEvent`, `ResponseHeaders`, `Duration`, `FirstTokenMs`, `wsReplayInput*`, `wsAccountFailoverReplayInput`, optional `Image*`/`BillingModel`. (`c.Set("openai_ws_http_bridge", true)` at `L605` requires `c != nil`, so `out.OpenAIWSMode` is strictly better.)
2. **`openai_ws_forwarder_ingress.go:710–728, 905–913`**: `L905–909` sets `bridgeLastResponseID = strings.TrimSpace(result.RequestID)` when `result.UpstreamTerminalEvent` is `"response.completed"` / `"response.done"` and binds it at `L912`; Turn 2+ validates `parent == bridgeLastResponseID` at `L711` or closes with `1008 StatusPolicyViolation`.
3. **Usage & Ops**: `openai_gateway_usage.go:459–463` records `result.RequestID` (`"resp_..."`) on WS turns (`usageUpstreamRequestIDPtr` at `upstream_request_id.go:45–48` returns `nil` for `wsMode == true`). `appendOpsUpstreamError` (`mistral_acp.go:935–942`) logs `attempt.RequestID` directly and is untouched.
4. **All HTTP endpoints (`OpenAIWSMode == false`)**: `/v1/responses` HTTP (`openai_gateway_forward.go:29,1414`), `/v1/chat/completions` (`mistral_acp.go:150`), and `/v1/messages` (`openai_gateway_messages.go:38`) ALL have `OpenAIWSMode == false`, so `out.RequestID` still gets Mistral's physical `X-Request-Id`.
5. **Edge cases**:
   - `*result == nil && measured` (`mistral_acp.go:904–907`): allocates `&OpenAIForwardResult{Model: state.model, UpstreamModel: upstreamModel, UpstreamEndpoint: "/v1/chat/completions"}` (`OpenAIWSMode == false, RequestID == ""`); `preserveResponseID` is `false` -> `out.RequestID` gets `turn.requestID`/`attempt.RequestID` for billing dedup, and `bridgeErr != nil` returns before `L905`.
   - Early WS error (`OpenAIWSMode == true, RequestID == ""`): computing `preserveResponseID := out.OpenAIWSMode && out.RequestID != ""` **once before L920** keeps L920 and L931 consistent (both populate fallback ID when empty; neither overwrites `"resp_..."` when non-empty).

### Exact Minimal Code Diff (`0004-gateway-forwarding.patch` — `mistral_acp.go:919–933`)

```go
	// On the WebSocket HTTP bridge, out.RequestID holds the client-visible
	// response.id ("resp_...") that ingress stores as bridgeLastResponseID
	// for Turn 2+ previous_response_id validation. Keep it intact so ACP
	// upstream X-Request-Id values do not break multi-turn continuation.
	preserveResponseID := out.OpenAIWSMode && out.RequestID != ""
	if !preserveResponseID {
		out.RequestID = firstNonEmpty(turn.requestID, out.RequestID)
	}
	if firstTokenMs != nil {
		out.FirstTokenMs = firstTokenMs
	}
	out.Duration = time.Since(state.started)
	if len(turn.attempts) > 0 {
		out.UpstreamModel = firstNonEmpty(upstreamModel, out.UpstreamModel)
	}
	for i, attempt := range turn.attempts {
		out.UpstreamResponseModel = firstNonEmpty(attempt.ReportedModel, out.UpstreamResponseModel)
		out.UpstreamEndpoint = firstNonEmpty(attempt.Endpoint, out.UpstreamEndpoint)
		if !preserveResponseID {
			out.RequestID = firstNonEmpty(attempt.RequestID, out.RequestID)
		}
		out.UpstreamHeaders = attempt.Headers
```

---

## 3. A4: `HasIdentifiedTokenPricing` & `HasIdentifiedPositiveTokenPricing`

### Verified Upstream Semantics & Constraints (`v0.2.28`)

- `billing_service.go:1615–1657` & `response_model_billing_test.go:357–381`: `HasIdentifiedTokenPricing` / `HasIdentifiedPositiveTokenPricing` require **deterministic catalog/exact-map identification** (rejecting substring/family guessing; `Positive` also requires `InputCostPerToken > 0 || OutputCostPerToken > 0`).
- Callers: `openai_gateway_usage.go:322,661` and `gateway_usage_billing.go:964,1292` (composite remap billing & response-model billing gate).
- **Must NOT match offline `mistralFamilyPrices`**: `mistralFamilyPrices` ends with a `{"", .15, .15}` catch-all (`mistral.go:79`), so matching it would let forged `"mistral-made-up-v99"` pass.
- **0 edits to `pricing_service.go` AND 0 edits to `getModelPricingAtOnce`**: leaving `getModelPricingAtOnce(..., identifiedOnly=true)` untouched is essential so Pass 2 tag-stripping on Ollama Cloud `"mistral-large-3:675b-cloud"` (`stripped = "mistral-large-3"`) cannot hijack Ollama via LiteLLM `"mistral/mistral-large-3"`.
- **Single shared helper (zero duplication)**: in `pricing_service.go:1289–1323`, `GetModelPricing("mistral/" + model)` differs from `GetIdentifiedModelPricing("mistral/" + model)` only by Claude `matchByModelFamily` and OpenAI `gpt-` fallback. Sharing `mistralIdentifiedPricing` across `mistralFallbackPricing`, `HasIdentifiedTokenPricing`, and `HasIdentifiedPositiveTokenPricing` removes duplication and avoids accidental Claude matches.
- **Ollama Cloud isolation**: `isMistralModel` rejects colon-tagged names, so `mistralIdentifiedPricing` returns `nil` for `"mistral-large-3:675b"` (still `true` via `s.fallbackPrices`) and `"devstral:24b"` (still `false`).
- **Sibling spacing**: distance from `gemini-decisions` (`L1224`) to `L1634`/`L1654` is **`d = 410 / 430`**.

### Exact Minimal Code Diffs (`0001-platform-catalog.patch`)

**`backend/internal/service/mistral.go` (replace L82–101)**:
```go
// mistralIdentifiedPricing resolves an identified LiteLLM "mistral/<model>"
// token price card without falling back to mistralFamilyPrices prefix guesses.
func (s *BillingService) mistralIdentifiedPricing(model string) *LiteLLMModelPricing {
	if s == nil || s.pricingService == nil {
		return nil
	}
	bare := strings.TrimPrefix(strings.ToLower(strings.TrimSpace(model)), "mistral/")
	if !isMistralModel(bare) {
		return nil
	}
	if live := s.pricingService.GetIdentifiedModelPricing("mistral/" + bare); live != nil && !live.TokenPricingAbsent {
		return live
	}
	return nil
}

// mistralFallbackPricing prices Mistral-owned models. LiteLLM keys Mistral
// prices only as "mistral/<model>", which the shared lookup never tries.
func (s *BillingService) mistralFallbackPricing(model string) *ModelPricing {
	model = strings.TrimPrefix(model, "mistral/")
	if !isMistralModel(model) {
		return nil
	}
	if live := s.mistralIdentifiedPricing(model); live != nil {
		return &ModelPricing{InputPricePerToken: live.InputCostPerToken, OutputPricePerToken: live.OutputCostPerToken, CacheReadPricePerToken: live.CacheReadInputTokenCost}
	}
	base := strings.TrimPrefix(model, "ft:")
	for _, family := range mistralFamilyPrices {
		if strings.HasPrefix(base, family.prefix) {
			return &ModelPricing{InputPricePerToken: family.input * 1e-6, OutputPricePerToken: family.output * 1e-6, CacheReadPricePerToken: family.input * 1e-7}
		}
	}
	return nil
}
```

**`backend/internal/service/billing_service.go` (L1634 & L1654)**:
```go
// In HasIdentifiedTokenPricing (after L1633):
		if s.mistralIdentifiedPricing(model) != nil {
			return true
		}

// In HasIdentifiedPositiveTokenPricing (after L1653):
		if pricing := s.mistralIdentifiedPricing(model); pricing != nil {
			return pricing.InputCostPerToken > 0 || pricing.OutputCostPerToken > 0
		}
```

---

## 4. A5: `activeModelRateLimitDiagnostic` & Reason Registry (`model_rate_limit.go`)

### Verified Upstream Callers & Anti-Redundancy Design (`v0.2.28`)

- `model_rate_limit.go:81–154`: `activeModelRateLimitDiagnostic(ctx, requestedModel)` returns the longest-remaining `modelRateLimitDiagnostic{Scope, Reason, Remaining}` with `Reason` normalized against `modelRateLimitDiagnosticReasonPrefixes` (`L115–133`). Callers: `gateway_scheduling.go:2744`, `openai_account_scheduler.go:1395`.
- **Never append `MistralRateLimitScopeKeys` to `modelRateLimitKeysForRequest`**: that would falsely block `vibe_http`/`vibe_acp` accounts with `allow_api_fallback: true` when only `mistral:vibe` is cooled down.
- **Reuse `mistralLaneDecision` (zero duplication)**: refactor `a.mistralLane(now)` (`mistral.go:212–284`) to delegate to `a.mistralLaneDecision(now)` returning an extra `blockedScope string` (keeping `a.mistralLane`'s 4-return signature intact). Tracks each wallet's winning cause (`"mistral:vibe"`/`"mistral:api"` initially; `"mistral:budget"` when extended by snapshot exhaustion `initial_budget <= 0 && !payg` or `used_percent >= 100 && !payg`; `"mistral:overage"` when extended by overage, even when clamped to `reset_at`).
  - Persisted hold (`mistral:shared`/`vibe`/`api`/`overage`) -> `normalizeModelRateLimitDiagnosticReason(a.modelRateLimitReason(scope))` (`"mistral_upstream_limit"` for real holds; `"other"` for unknown/empty reasons).
  - Snapshot exhaustion -> `Scope: "mistral:budget"`, `Reason: "mistral_budget_exhausted"`.
  - Eligible accounts (incl. `vibe` held + `allow_api_fallback` + `api` healthy) or invalid settings (`err != nil`) -> `ok == false`.
  - Stale `mistral:vibe` hold in `payg` mode with shared `reset_at` -> accurately reports `api`'s scope/reason.
  - Concurrent longer model-specific hold in `modelRateLimitKeysForRequest` -> still wins via `remaining > best.Remaining`.
- **Patch split & sibling spacing**: `mistral.go` (`0001`, compiles standalone against `v0.2.28` `modelRateLimitDiagnostic`) + `model_rate_limit.go` (`0005`, **0 sibling plugins** touch it).

### Exact Minimal Code Diffs

**`backend/internal/service/mistral.go` (`0001-platform-catalog.patch`)**:
```go
const (
	mistralModeVibeHTTP          = "vibe_http"
	mistralModeVibeACP           = "vibe_acp"
	mistralBaseURL               = "https://api.mistral.ai/v1"
	mistralDefaultWalletCooldown = 6 * time.Hour
	mistralMaxWalletCooldown     = 32 * 24 * time.Hour
	mistralUpstreamLimitReason   = "mistral_upstream_limit"
	mistralBudgetExhaustedReason = "mistral_budget_exhausted"
	mistralBudgetScopeKey        = "mistral:budget"
)
```
```go
func (a *Account) mistralLane(now time.Time) (lane mistralLane, canFallback bool, blockedUntil time.Time, err error) {
	lane, canFallback, blockedUntil, _, err = a.mistralLaneDecision(now)
	return lane, canFallback, blockedUntil, err
}

func (a *Account) mistralRateLimitDiagnostic(now time.Time) (modelRateLimitDiagnostic, bool) {
	lane, _, blockedUntil, scope, err := a.mistralLaneDecision(now)
	if err != nil || lane != laneUnavailable || !blockedUntil.After(now) {
		return modelRateLimitDiagnostic{}, false
	}
	reason := mistralBudgetExhaustedReason
	if scope != mistralBudgetScopeKey {
		reason = normalizeModelRateLimitDiagnosticReason(a.modelRateLimitReason(scope))
	}
	return modelRateLimitDiagnostic{Scope: scope, Reason: reason, Remaining: blockedUntil.Sub(now)}, true
}

func (a *Account) mistralLaneDecision(now time.Time) (lane mistralLane, canFallback bool, blockedUntil time.Time, blockedScope string, err error) {
	// Same logic as mistral.go:213-284, adding walletScope := [2]string{"mistral:vibe", "mistral:api"},
	// extend(until, scope) passing mistralBudgetScopeKey for snapshot exhaustion and
	// "mistral:overage" for overage, and returning "mistral:shared" / walletScope[1] / walletScope[0].
}
```
Replace `"mistral_upstream_limit"` literals at `mistral.go:562,566` with `mistralUpstreamLimitReason`.

**`backend/internal/service/model_rate_limit.go` (`0005-quota-account-policy.patch`)**:
```go
// At L95 (activeModelRateLimitDiagnostic):
	best := modelRateLimitDiagnostic{}
	found := false
	if a.Platform == PlatformMistral {
		if diag, ok := a.mistralRateLimitDiagnostic(time.Now()); ok {
			best, found = diag, true
		}
	}

// At L133 (modelRateLimitDiagnosticReasonPrefixes):
	bedrockThrottlingReason,
	mistralUpstreamLimitReason,
	mistralBudgetExhaustedReason,
}
```

---

## 5. B-Series Redundancy Cleanup Verdicts

- **B1 (`account_repo_mistral_quota.go:60–65` vs `scheduler_cache.go:1656`) — REMOVE**:
  - `filterSchedulerCredentials` (`scheduler_cache.go:1656–1661`) now projects `"account_mode"` whenever `ok && value != nil` (identical for valid strings `"vibe_acp"`, invalid non-strings `123`, and absent keys).
  - Only difference is explicit JSON `null`, which all admin write paths (`CreateAccount` L455, `UpdateAccount` L932, `BulkUpdateAccounts` L1116) reject via `mistralAccountSettings` (`UpdateCredentials` is OAuth-only at `account_credentials_persistence.go:28`), `allow_api_fallback` at L67 already uses `value != nil`, and raw SQL tampering still fails closed at forward time.
  - `TestMistralSchedulerMetadataProjection` (`test_account_repo_mistral_quota_test.go:42–64`) **passes cleanly** without lines 60–65. Keep lines 66–73 (`allow_api_fallback` + `MistralManagedExtraKeys`).
- **B2 (`admin_account.go:1101`) — REMOVE** *(already cleaned in workspace `0005`)*:
  - `v0.2.28` L1101 prefetches `cachedTargets` whenever `len(input.Credentials) > 0 || ... || len(input.Extra) > 0`, which strictly subsumes `modeTouched || fallbackTouched`. Drop L1101 edit; compute `modeTouched`/`fallbackTouched` right before the validation loop at L1121.
- **B3 (`UserPlatformQuotaModal.spec.ts`) — DROP HUNKS #2–#5, KEEP #1 ONLY** *(already cleaned in workspace `0006`)*:
  - Verified full file (`L1–412`): L148, L164, L186, L319 all use `QUOTA_PLATFORMS.length`; zero other hardcoded counts exist. Only L118 (`'mistral'` after `'ollama_cloud'`) is needed.
- **B4 (`mistral_http.go:1087–1091`) — RECOMMEND KEEP (with exact Remove option)**:
  - Verified via `rg -g '!*_test.go'`: `ProxyResponsesWebSocketFromClient` (`openai_ws_forwarder_ingress.go:816`) is the **only** production caller of `proxyOpenAIWSHTTPBridgeTurn`; `L254,320` (`gjson.Result.String()`) + `L710–728` reject every Turn 1 non-null/non-empty `previous_response_id` for `PlatformMistral` with `StatusPolicyViolation` before `proxyOpenAIWSHTTPBridgeTurn` runs.
  - However, `apicompat.ResponsesToChatCompletionsRequestWithOptions` silently ignores `PreviousResponseID`, `validateMistralResponsesHistory` (`mistral.go:330`) stays required for HTTP `/v1/responses` (`openai_gateway_forward.go:24`), and `test_mistral_service_test.go:370–376` directly tests `doMistralWSBridgeRequest` & `proxyOpenAIWSHTTPBridgeTurn` for `StatusPolicyViolation`.
  - **Recommended: KEEP** the 5-line guard in Mistral-owned `mistral_http.go` (0 upstream hunks, defense-in-depth for direct bridge callers, zero test churn).
  - **Remove option**: delete L1087–1091, drop unused `payload`/`turn` params from `doMistralWSBridgeRequest` + `openai_ws_http_bridge.go:622`, drop unused `coderws` import (`mistral_http.go:23`), and replace `test_mistral_service_test.go:370–376` with a `validateMistralResponsesHistory` test (and optional ingress WS test).

---

## 6. Cross-Check Summary

### Files Touched Per Patch & Zero-Touch Invariants

- **`0001`** (18 upstream + `mistral.go`): 12 `ollama_cloud` re-anchors + offsets; **A1-1/A3** (`mistral.go` `isMistralModel`, `billing_service.go:1235`); **A4** (`mistral.go` `mistralIdentifiedPricing`, `billing_service.go:1634,1654`); **A5** (`mistral.go` `mistralLaneDecision` + `mistralRateLimitDiagnostic` + reason constants).
- **`0002`** & **`0003`**: **BYTE-IDENTICAL** (0 edits).
- **`0004`** (11 upstream + `mistral_acp.go`, `mistral_http.go`): 2 `ollama_cloud` re-anchors + offsets; **A2-1** (`mistral_acp.go:920,931`); **B4** (keep recommended).
- **`0005`** (6 upstream + `account_repo_mistral_quota.go`, `mistral_usage.go`): **A5** (`model_rate_limit.go:95,133`); **B1** (`account_repo_mistral_quota.go` drop L60–65); **B2** (`admin_account.go` drop L1101, keep L1042/L1121).
- **`0006`** (19 upstream + 3 Mistral UI files): 10 `ollama_cloud` re-anchors (`CreateAccountModal.spec.ts:827` = `['OpenCode', 'Command Code', 'Cline', 'Mistral', 'Ollama']`, `platformCatalog.builtin.json` order matches `domain/platforms.go`); **B3** (`UserPlatformQuotaModal.spec.ts` hunk #1 only).
- **Zero edits verified**: `pricing_service.go`, `CNProviderQuotaCell.vue`, `cnProviders.ts`, `openai_model_mapping.go`. All 54 modified upstream files remain 100% disjoint across `0001..0006`.

### Verified Sibling Coexistence Spacing (`d >= 4` on `v0.2.28`)

| Shared File | Sibling Plugin | Mistral Anchor | Sibling Anchor | Exact `d` |
|---|---|---|---|---|
| `billing_service.go` | `gemini-decisions` | `L1235`, `L1634`, `L1654` | `L1224`, `L790/840` | **`11`, `410`, `430`** |
| `admin_account.go` | `codex-candy-eval` | `L733` | `L738` | **`5`** |
| `admin_account.go` | `sub2api-quota-extension` | `L158, 456, 676, 733, 863, 938, 1042, 1081, 1121, 1845` | `L167, 519, 644, 761, 784, 953, 1017, 1064, 1237` | **`8, 63, 30, 28, 79, 14, 25/12, 17, 57/116, >500`** |
| `scheduler_cache.go` | `sub2api-quota-extension` | `L1577` | `L1755+` | **`>170`** |
| `model_rate_limit.go` | *(none)* | `L44, 60, 95, 133` | None | **0 shared plugins** |
| `account_repo.go`, `Edit/CreateAccountModal.vue`, `en/zh/admin/accounts.ts` | `sub2api-quota-extension` | Unchanged | Unchanged | **`6/29, 6/6/13, 14/8/9/4, 4`** |

### Non-Tautological Regression Tests to Add / Update

1. **`tests/test_mistral_service_test.go` — `TestMistralCatalogPricingAndMetadata` (A1-1, A3, A4)**:
   - `isMistralModel` `true` for `mistral-large-3`, `mistral-large-3-latest`, `mistral-large-3-2512`, `ft:mistral-large-3:org:id`; `false` (and `DetectModelPlatform == ("", false)`) for `mistral-large-3:675b`, `mistral-large-3:675b-cloud`, `devstral:24b`, `codestral:22b`, `mixtral:8x7b`, `mistral-nemo:12b`, `mistral-small3.2:24b`, `ministral-3:8b`, `ollama/mistral-large-3:675b`.
   - Offline `NewBillingService`: `mistral-large-3:675b` & `mistral-large-3:675b-cloud` -> `$0.50/$1.50` (`$0.50` cache); `mistral-large-3`, `mistral-large-3-latest`, `ft:mistral-large-3:org:id` -> `$0.70/$2.10` (`$0.07` cache); `devstral:24b`/`codestral:22b`/`mixtral:8x7b`/`mistral-nemo:12b` -> `ErrModelPricingUnavailable`.
   - Live `PricingService` with `"mistral/mistral-large-3"` (`$2/$6`), `"mistral/mistral-small-latest"` (`$1/$2`), `"mistral/mistral-zero-exp"` (`$0/$0`): `GetModelPricing("mistral-large-3") == $2/$6`, `GetModelPricing("mistral-large-3:675b-cloud") == $0.50/$1.50`; `HasIdentifiedTokenPricing` / `HasIdentifiedPositiveTokenPricing` = `(true, true)` for `mistral-small-latest`, `(true, false)` for `mistral-zero-exp`, `(false, false)` for `mistral-made-up-v99` & `devstral:24b`, `(true, true)` for `mistral-large-3:675b`; offline `HasIdentifiedTokenPricing("mistral-small-latest") == false`.
2. **`tests/test_mistral_service_test.go` — `TestMistralGatewayACPAndResponsesBridge` (A2-1)**:
   - Run `proxyOpenAIWSHTTPBridgeTurn` on `mistralModeVibeACP` (`svc.mistral.manager = manager`): assert `result.OpenAIWSMode == true`, `result.UpstreamTerminalEvent == "response.completed"`, `result.RequestID == emittedResponseID` (starts with `"resp_"`, not `"req-1"`), and `result.Usage == OpenAIUsage{InputTokens: 7, OutputTokens: 3, CacheReadInputTokens: 2}`.
   - Keep HTTP `RequestID == "req-1"` assertion; add `finalizeMistralForward` check when `OpenAIWSMode == true && RequestID == ""` (or `result == nil && measured`) confirming fallback to `"req-1"`.
3. **`tests/test_mistral_service_test.go` — `TestMistralLaneStateAndModelLimits` (A5)**:
   - Persisted `mistral:api` (`"mistral_upstream_limit"`) -> `activeModelRateLimitDiagnostic` returns `(Scope: "mistral:api", Reason: "mistral_upstream_limit", ok: true)`; unknown reason `"test"` -> `Reason: "other"`.
   - Snapshot-exhausted `vibe_http` -> `(Scope: "mistral:budget", Reason: "mistral_budget_exhausted", ok: true)`; with `allow_api_fallback: true` -> `ok: false`.
   - `payg` with snapshot-exhausted `api` + stale `mistral:vibe` at same `reset_at` -> `(Scope: "mistral:budget", Reason: "mistral_budget_exhausted")`.
   - Longer per-model hold (`upstream_model_not_found`, 3h vs 1h wallet hold) -> per-model hold wins.
4. **`tests/test_account_repo_mistral_quota_test.go` — `TestMistralSchedulerMetadataProjection` (B1)**:
   - Existing `vibe_acp` assertion verifies native `filterSchedulerCredentials`; optionally add non-string `account_mode: 123` projection check.

## Caveats / Not Found

- Read-only static research; no patches, source files, or tests were modified or executed.
- Workspace `plugins/sub2api-mistral-provider/patches/` currently holds an uncommitted prior rebase attempt that already applied **B2** and **B3** (and moved `mistralFallbackPricing` to L1571 without A1-1); implementation must apply this verified design cleanly to `0001`, `0004`, `0005` (and tests).
