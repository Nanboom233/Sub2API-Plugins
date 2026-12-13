# Research: Sub2API Breaking-Changes Audit (`plugins/sub2api-mistral-provider/patches/0001..0006`)

- **Query**: Strict line-by-line audit of all 58 modified upstream files (47 prod + 11 test) across `plugins/sub2api-mistral-provider/patches/0001..0006` against `.trellis/spec/backend/quality-guidelines.md#no-breaking-changes-towards-sub2api` (**NO BREAKING CHANGES TOWARDS Sub2API**).
- **Scope**: Internal (`plugins/sub2api-mistral-provider/patches/0001..0006` cross-checked against pristine upstream `Wei-Shaw/sub2api v0.2.27`, commit `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`).
- **Date**: 2026-12-10
- **Spec Rule**: `.trellis/spec/backend/quality-guidelines.md:60-66` (`### No Breaking Changes Towards Sub2API`):
  - Keep upstream function signatures, struct fields, HTTP routes, JSON payloads, and database schemas unchanged for existing platforms.
  - Keep all plugin behavior strictly additive and scoped to the target plugin or platform.
  - Do not alter behavior, defaults, error responses, or UI flows for unrelated upstream platforms.
  - Update existing upstream test fixtures only when upstream tests explicitly enumerate registered platforms or static lists.

## Executive Summary

| Patch | Modified Upstream Files | Confirmed Violations (MUST FIX) | Borderline / Over-Intrusive (SHOULD SCOPE) | Verified Clean Additive |
| --- | ---: | ---: | ---: | ---: |
| `0001-platform-catalog.patch` | 20 (14 prod + 6 test) | 5 | 1 | 14 (8 prod + 6 test) |
| `0002-runtime-install.patch` | 0 (3 new) | 0 | 0 | 0 |
| `0003-runtime-session.patch` | 0 (3 new) | 0 | 0 | 0 |
| `0004-gateway-forwarding.patch` | 11 (11 prod + 0 test) | 1 | 7 | 3 (3 prod) |
| `0005-quota-account-policy.patch` | 6 (6 prod + 0 test) | 2 | 1 | 3 (3 prod) |
| `0006-admin-ui.patch` | 21 (16 prod + 5 test) | 2 | 2 | 17 (12 prod + 5 test) |
| **Total** | **58 (47 prod + 11 test)** | **10** | **11** | **37 (26 prod + 11 test)** |

All 11 modified upstream test files (6 Go + 5 Vitest) were verified to ONLY update explicit platform-enumeration lists/counts. The 10 confirmed breaking changes / spec violations are concentrated in shared backend/frontend production files where Mistral edits altered signatures, global model/pricing/routing/catalog logic, shared SQL/bulk-update semantics, or shared SSE/UI components for non-Mistral platforms.

---

## 1. Confirmed Breaking Changes / Spec Violations (MUST REVERT/FIX)

### 1.1 `backend/internal/service/account_test_service.go` (`0004:14-192`, `+81 -43`)

- **Locations**: `0004-gateway-forwarding.patch:28-34` (Hunk 2), `0004-gateway-forwarding.patch:37-191` (Hunk 3). (Hunk 1 at `0004:22-24` is clean.)
- **Quoted Diff**:
```diff
@@ -2186,7 +2189,7 @@ func (s *AccountTestService) testOpenAIChatCompletionsConnection(
-	return s.processOpenAIChatCompletionsStream(c, resp.Body)
+	return s.processOpenAIChatCompletionsStream(c, resp.Body, account)
 }
```
```diff
-func (s *AccountTestService) processOpenAIChatCompletionsStream(c *gin.Context, body io.Reader) error {
-	reader := bufio.NewReader(body)
+func (s *AccountTestService) processOpenAIChatCompletionsStream(c *gin.Context, body io.Reader, account *Account) error {
+	reader := newBoundedSSELineReader(body, s.cfg)
+	var parser openAICompatSSEFrameParser
...
+	emitChunk := func(reasoning, text string) {
+		if reasoning != "" {
+			prefix := ""
+			if !inReasoning {
+				if emittedContent {
+					prefix = "\n\n[思考] "
+				} else {
+					prefix = "[思考] "
+				}
...
+			if inReasoning {
+				prefix = "\n\n[回复] "
...
 			if msg, ok := errData["message"].(string); ok && msg != "" {
-				errorMsg = msg
+				errorMsg = scrubMistralClientError(account, msg)
 			}
...
-				if text, ok := delta["content"].(string); ok && text != "" {
-					s.sendEvent(c, TestEvent{Type: "content", Text: text})
-				}
+				reasoning, _ := delta["reasoning_content"].(string)
+				text, _ := delta["content"].(string)
+				emitChunk(reasoning, text)
...
+		if !errors.Is(err, io.EOF) {
+			return s.sendErrorAndEnd(c, fmt.Sprintf("Chat Completions stream read error from /v1/chat/completions: %s", scrubMistralClientError(account, err.Error())))
+		}
```
- **Exact Non-Mistral Impact**:
  1. **Upstream signature break**: Changes `processOpenAIChatCompletionsStream` from `(c *gin.Context, body io.Reader) error` to 3 arguments `(..., account *Account)`, breaking any upstream caller/test/plugin invoking the 2-arg method.
  2. **Alters SSE output & UI presentation for all 9 existing OpenAI-compatible platforms** (OpenAI, Grok, Kimi, Zhipu, DeepSeek, MiniMax, OpenCode Go, Command Code, Cline): Upstream emitted `content` directly and ignored `reasoning_content`; patched code injects hardcoded Chinese prefixes `"[思考] "`, `"\n\n[思考] "`, and `"\n\n[回复] "` into `TestEvent{Type: "content"}` for every reasoning model test.
  3. **Alters SSE framing for non-Mistral streams**: Replaces `bufio.NewReader.ReadString('\n')` immediate per-`data:` dispatch (`account_test_service.go:2902-2928` upstream) with `newBoundedSSELineReader` + `openAICompatSSEFrameParser`, which buffers lines until a blank line `\n\n` (failing `json.Unmarshal` if a non-Mistral server sends single-`\n`-delimited `data:` lines without blank lines) and imposes bounded line limits.
  4. **Rewrites error responses for non-Mistral platforms**: Runs `scrubMistralClientError(account, ...)` (`0004:1238-1241`), redacting base URLs/headers/secrets from error messages for OpenAI/CN/Cline/Command Code accounts where upstream passed error text through verbatim.
- **Minimal Strictly-Additive Replacement**: Revert Hunks 2 and 3 completely (`account_test_service.go` becomes `+3 -0`, keeping ONLY Hunk 1's `if account.Platform == PlatformMistral { return s.testMistralConnection(c, account, modelID, prompt) }`). Put Mistral's stream reader (`processMistralTestStream`) in `mistral_acp.go` (or `mistral_http.go`) and call it solely from `testMistralConnection`. (Update `tests/test_mistral_service_test.go:1459` accordingly.)

---

### 1.2 `frontend/src/components/account/CNProviderQuotaCell.vue` (`0006:48-305`, `+126 -46`)

- **Locations**: `0006-admin-ui.patch:52-304` (rewrites `-46` lines of a 212-line upstream component).
- **Quoted Diff (Key Hunks)**:
```diff
-const lastAutoProbeAt = new Map<number, number>()
+const MISTRAL_FORBIDDEN_BACKOFF_MS = 15 * 60 * 1000
...
+const connectionKey = computed(() => {
+  ...
+  const baseUrls = creds?.api_base_urls as Record<string, unknown> | undefined
+  return `${props.account.proxy_id ?? ''}|${creds?.account_mode ?? ''}|${creds?.api_protocol ?? ''}|${creds?.base_url ?? ''}|${baseUrls?.chat_completions ?? ''}`
+})
+const autoProbeKey = computed(() =>
+  props.account.platform === 'mistral'
+    ? `${props.account.id}:${props.account.updated_at ?? ''}:${connectionKey.value}`
+    : `${props.account.id}:${connectionKey.value}`
+)
...
-// A list refresh replaces account.extra even when its quota snapshot is
-// unchanged. Keep a manual probe until the quota values or snapshot version
-// actually change, rather than reverting it on unrelated account updates.
-watch(
-  [snapshotData, () => readExtraString(`${props.account.platform}_usage_updated_at`)],
-  (next, previous) => {
-    if (JSON.stringify(next) !== JSON.stringify(previous)) probeData.value = null
-  }
-)
...
-const handleProbe = async () => {
+const handleProbe = async (manual = true) => {
   if (loading.value) return
   const generation = ++probeGeneration
   const accountID = props.account.id
+  const capturedConn = connectionKey.value
+  const capturedSnap = snapshotKey.value
...
+  const isCurrent = () =>
+    generation === probeGeneration &&
+    accountID === props.account.id &&
+    capturedConn === connectionKey.value &&
+    capturedSnap === snapshotKey.value
...
 watch(
-  [() => props.account.id, () => props.account.platform],
-  () => {
+  [() => props.account.id, () => props.account.platform, () => props.account.updated_at, connectionKey, snapshotKey],
+  ([id, platform, updatedAt, conn, snap], [prevId, prevPlatform, prevUpdatedAt, prevConn, prevSnap]) => {
+    const identityOrSnapChanged = id !== prevId || platform !== prevPlatform || conn !== prevConn || snap !== prevSnap
...
     probeGeneration++
     probeData.value = null
     error.value = null
     loading.value = false
```
- **Exact Non-Mistral Impact** (affects all 6 existing upstream platforms using `CNProviderQuotaCell`: Kimi, Zhipu, MiniMax, OpenCode Go, Command Code, Cline):
  1. **In-flight manual probe cancellation & error loss**: Upstream `v0.2.27` (`CNProviderQuotaCell.vue:127-132, 203-211`) intentionally used TWO separate watchers: snapshot changes ONLY cleared `probeData.value = null` (leaving `probeGeneration`, `loading`, and `error` untouched), while `probeGeneration++` / `error = null` / `loading = false` ran ONLY on `[account.id, account.platform]` changes. Patched code merges `connectionKey` and `snapshotKey` into the reset watcher AND adds `capturedSnap === snapshotKey.value` / `capturedConn === connectionKey.value` to `isCurrent()`. Now if a periodic table refresh delivers a newer `*_usage_updated_at` or `proxy_id`/`base_url` change while a Zhipu/Kimi/MiniMax/OpenCode/CommandCode/Cline manual probe is in flight, the manual probe's result or error is **silently discarded** and `error.value` is wiped!
  2. **Debounce semantics changed**: Deletes local `lastAutoProbeAt = new Map<number, number>()` keyed strictly by `account.id` and replaces it with shared `cnQuotaAutoProbeUntil` keyed by `${account.id}:${connectionKey}` for ALL non-Mistral platforms, bypassing the 5-minute per-account auto-probe debounce whenever `proxy_id`, `account_mode`, `api_protocol`, or `base_url` changes.
  3. **Snapshot object shape & heavy rewrite**: Rewrites `snapshotData` return object and `@click="handleProbe()"` across `-46` deleted lines.
- **Minimal Strictly-Additive Replacement**:
  - **Recommended (0 edits to `CNProviderQuotaCell.vue` and `api/admin/cnProviders.ts`)**: Create a dedicated `frontend/src/components/account/MistralQuotaCell.vue` mounted via a 1-line `v-if="account.platform === 'mistral'"` branch in `AccountUsageCell.vue:543-553` (verified zero overlap with `sub2api-quota-extension`, which only touches `AccountUsageCell.vue:687+`).
  - **Alternative**: Restore upstream `lastAutoProbeAt`, both watchers, `snapshotData`, and `handleProbe()` verbatim for `props.account.platform !== 'mistral'`, and guard all Mistral-specific logic behind `props.account.platform === 'mistral'`.

---

### 1.3 `backend/internal/service/account.go` (`0001:174-188`, `+3 -1`)

- **Location**: `0001-platform-catalog.patch:178-188`.
- **Quoted Diff**:
```diff
@@ -1576,7 +1576,9 @@ func (a *Account) GetAPIProtocol() string {
 	case APIProtocolAdaptive:
 		return APIProtocolAdaptive
 	case APIProtocolAnthropic:
-		return APIProtocolAnthropic
+		if a.providerSupportsProtocol(APIProtocolAnthropic) {
+			return APIProtocolAnthropic
+		}
 	case APIProtocolResponses:
 		if a.SupportsNativeCNResponses() {
 			return APIProtocolResponses
```
- **Exact Non-Mistral Impact**: In upstream `v0.2.27`, `providerProfiles[PlatformCline]` (`provider_profile.go:212-223`) ONLY registers `APIProtocolChatCompletions` in `Modes[AccountModePayG].BaseURLs`, so `a.providerSupportsProtocol(APIProtocolAnthropic)` returns **`false`** for `PlatformCline`. Upstream `GetAPIProtocol()` returned `APIProtocolAnthropic` unconditionally when `credentials["api_protocol"] == "anthropic"` (e.g., a Cline account pointed at a custom Anthropic-compatible relay). With this unguarded check, existing `PlatformCline` accounts (and any custom/dynamic platform lacking an `anthropic` default base URL) silently change behavior from `APIProtocolAnthropic` to `APIProtocolChatCompletions`.
- **Minimal Strictly-Additive Replacement**:
```go
	case APIProtocolAnthropic:
		if a.Platform != PlatformMistral {
			return APIProtocolAnthropic
		}
```

---

### 1.4 `backend/internal/service/billing_service.go` (`0001:189-225`, `+11 -1`)

- **Locations**: `0001-platform-catalog.patch:196-203` (Hunk 1), `0001:210-212` (Hunk 2), `0001:220-222` (Hunk 3).
- **Quoted Diff**:
```diff
@@ -299,7 +299,11 @@ const (
 func isDeepSeekModel(model string) bool {
-	return strings.HasPrefix(strings.ToLower(strings.TrimSpace(model)), "deepseek-")
+	lower := strings.ToLower(strings.TrimSpace(model))
+	if isMistralModel(lower) {
+		return false
+	}
+	return strings.HasPrefix(lower, "deepseek-")
 }
```
```diff
+	for id, model := range mistralModels {
+		s.fallbackPrices[id] = &ModelPricing{InputPricePerToken: model.InputPrice * 1e-6, CacheReadPricePerToken: model.CachePrice * 1e-6, OutputPricePerToken: model.OutputPrice * 1e-6}
+	}
```
```diff
+	if model := mistralModelSpecFor(modelLower); model.ID != "" {
+		return s.fallbackPrices[model.ID]
+	}
```
- **Exact Non-Mistral Impact**: `isMistralModel` (`mistral.go:688-692`) matches `"deepseek-v4-1-flash-1017"` (`mistral.go:322,590`), and `isDeepSeekModel` is platform-agnostic (`billing_service.go:1803` drives DeepSeek's 2× peak/off-peak multiplier; `billing_service.go:2121` enforces DeepSeek official Flash/Pro rates on LiteLLM/fallback pricing). Excluding `"deepseek-v4-1-flash-1017"` from `isDeepSeekModel` and inserting `"deepseek-v4-1-flash-1017"` + `"zai-glm-*"` into global `fallbackPrices` / `getFallbackPricing` **alters billing rates and disables the 2× DeepSeek peak multiplier globally**, including for existing `PlatformDeepseek` and non-Mistral relay accounts serving `deepseek-v4-1-flash-1017` (upstream explicitly specifies at `billing_service.go:296-298` that ALL `deepseek-*` models fall under DeepSeek Flash rates + peak multiplier).
- **Minimal Strictly-Additive Replacement**: Revert Hunk 1 (`isDeepSeekModel` completely untouched). Remove `"deepseek-v4-1-flash-1017"` and `"zai-glm-*"` from global Mistral fallback pricing so Hunks 2–3 only cover Mistral-owned model IDs.

---

### 1.5 `backend/internal/service/composite_platform.go` (`0001:239-260`, `+4 -0`)

- **Location**: `0001-platform-catalog.patch:252-260` (Hunk 2; Hunk 1 at `0001:247-248` is clean).
- **Quoted Diff**:
```diff
@@ -193,6 +195,8 @@ func DetectModelPlatform(model string) (string, bool) {
 		return PlatformKimi, true
 	case strings.HasPrefix(normalized, "glm-"):
 		return PlatformZhipu, true
+	case isMistralModel(normalized):
+		return PlatformMistral, true
 	case strings.HasPrefix(normalized, "deepseek-"):
 		return PlatformDeepseek, true
```
- **Exact Non-Mistral Impact**: Placed **before** `case strings.HasPrefix(normalized, "deepseek-"):`, and `isMistralModel` matches `"deepseek-v4-1-flash-1017"` (`mistral.go:689`). In upstream `v0.2.27`, `DetectModelPlatform("deepseek-v4-1-flash-1017")` returned `(PlatformDeepseek, true)`. Patched code changes it to `(PlatformMistral, true)`, breaking composite-group platform auto-detection and routing for existing `PlatformDeepseek` accounts.
- **Minimal Strictly-Additive Replacement**: Remove `"deepseek-v4-1-flash-1017"` from `isMistralModel` and move `case isMistralModel(normalized):` to the **end** of the `switch` (after `PlatformTypeSafe`) so Mistral can never preempt any existing upstream platform.

---

### 1.6 `backend/internal/service/pricing_service.go` (`0001:1248-1305`, `+11 -3`)

- **Locations**: `0001-platform-catalog.patch:1254-1304` (all 4 hunks).
- **Quoted Diff**:
```diff
 func (s *PricingService) parsePricingData(body []byte) (map[string]*LiteLLMModelPricing, error) {
+	return s.parsePricingDataWithDefaults(body, true)
+}
+
+func (s *PricingService) parsePricingDataWithDefaults(body []byte, includeMistralDefaults bool) (map[string]*LiteLLMModelPricing, error) {
...
 	if len(result) == 0 {
 		return nil, fmt.Errorf("no valid pricing entries found")
 	}
+	if includeMistralDefaults {
+		s.mergeDefaultMistralPricing(result)
+	}
...
-		if parsed, err := s.parsePricingData(body); err == nil {
+		if parsed, err := s.parsePricingDataWithDefaults(body, false); err == nil {
...
-	data, err := s.parsePricingData(body)
+	data, err := s.parsePricingDataWithDefaults(body, false)
 	if err != nil {
 		return nil, "", err
 	}
 	data = s.mergeFallbackPricingData(data)
+	s.mergeDefaultMistralPricing(data)
 	data = s.mergeOverrideOnlyModels(data)
...
-	fallbackData, err := s.parsePricingData(fallbackBody)
+	fallbackData, err := s.parsePricingDataWithDefaults(fallbackBody, false)
```
- **Exact Non-Mistral Impact**:
  1. **Breaks `parsePricingData(body)` contract for all direct callers and 25 upstream unit tests**: Upstream `parsePricingData` is a pure parser of `body` (+ overrides) returning only entries parsed from `body`. Patched `parsePricingData` defaults `includeMistralDefaults = true` (even though **all 3** internal production callers in `pricing_service.go` had to be rewritten to pass `false`!), causing every direct call to `parsePricingData` with e.g. a 1-model OpenAI/Gemini JSON to silently inject 52 unrelated entries (`len(result)` jumps from `1` to `53`) and invoke `s.loadPricingOverrideEntries()` a second time.
  2. **Global catalog pollution for non-Mistral models**: `mergeDefaultMistralPricing` (`mistral.go:623-669`) injects `"deepseek-v4-1-flash-1017"` with `LiteLLMProvider: "mistral"` and `"zai-glm-*"` into the global `PricingService` map in `buildPricingData`, altering pricing resolution for non-Mistral accounts requesting those model IDs.
  3. **Unnecessary `-3` rewrites** of `mergeOverrideOnlyModels`, `buildPricingData`, and `mergeFallbackPricingData`.
- **Minimal Strictly-Additive Replacement**: Revert ALL changes to `parsePricingData`, `mergeOverrideOnlyModels`, and `mergeFallbackPricingData` (delete `parsePricingDataWithDefaults`, `-0` deletions). Keep only a single `+1 -0` call `s.mergeDefaultMistralPricing(data)` inside `buildPricingData` (strictly for Mistral-owned models, excluding `deepseek-v4-1-flash-1017` and `zai-glm-*`).

---

### 1.7 `backend/internal/service/upstream_models.go` (`0001:1339-1403`, `+39 -1`)

- **Locations**: `0001-platform-catalog.patch:1343-1353` (Hunk 1), `0001-platform-catalog.patch:1358-1401` (Hunk 2–3).
- **Quoted Diff**:
```diff
@@ -744,7 +744,11 @@ func matchModelsDevProviderByKnownHost(registry map[string]modelsDevProvider, ac
 	case "opencode.ai":
 		providerID = "opencode-go"
 	default:
-		return modelsDevProvider{}, false
+		if isOfficialMistralAPIHost(host) {
+			providerID = "mistral"
+		} else {
+			return modelsDevProvider{}, false
+		}
 	}
```
```diff
 type upstreamModelCapabilityEntry struct {
 	upstreamModelEntry
+	MaxContextLength         int64                      `json:"max_context_length"`
+	Capabilities             json.RawMessage            `json:"capabilities"`
...
 		entry := upstreamMetadataFromCapabilityEntry(modelID, capability)
+		if trimmedCaps := strings.TrimSpace(string(capability.Capabilities)); strings.HasPrefix(trimmedCaps, "{") {
+			...
+				if caps.Reasoning != nil {
+					reasoning := *caps.Reasoning
+					entry.Reasoning = &reasoning
+				}
+				if caps.Vision != nil {
+					...
+					if !hasModality("text") {
+						entry.InputModalities = append([]string{"text"}, entry.InputModalities...)
+					}
+					if *caps.Vision && !hasModality("image") {
+						entry.InputModalities = append(entry.InputModalities, "image")
+					}
+				}
+			}
+		}
+		if capability.MaxContextLength > 0 {
+			entry.ContextWindow = capability.MaxContextLength
+			entry.MaxContextWindow = capability.MaxContextLength
+		}
```
- **Exact Non-Mistral Impact**: `extractUpstreamModelCatalog` is shared across ALL platforms (OpenAI, OpenAI-compatible gateways/relays, Grok, Gemini, Antigravity, Anthropic, Kimi, Zhipu, DeepSeek, MiniMax, Command Code, Cline):
  1. **Silent model drop risk for non-Mistral catalogs**: Adding typed `MaxContextLength int64` to `upstreamModelCapabilityEntry` means any non-Mistral `/v1/models` payload containing `"max_context_length"` as a string (e.g. `"32768"`), float, or object causes `json.Unmarshal(raw, &capability)` at `upstream_models.go:1524` to error and `continue` — **silently dropping that model from `models` and `metadata`**.
  2. **Unconditional overwrite of existing non-Mistral capabilities**:
     - `entry.ContextWindow = capability.MaxContextLength` and `entry.MaxContextWindow = capability.MaxContextLength` **unconditionally clobber** upstream-parsed `context_window` / `max_context_window` / `limit.context` (violating upstream's fill-if-zero cascade at `upstream_models.go:1633-1642`).
     - `entry.Reasoning = &reasoning` **unconditionally clobbers** already-parsed top-level `reasoning` / `supportsThinking`.
     - When `capabilities.vision != nil` (even `false` on audio/embedding models), forcefully prepends `"text"` to `entry.InputModalities` without running `normalizeCodexInputModalities`.
  3. **Hunk 1 unnecessary `-1` rewrite**: Rewrites `default:` instead of adding `case "api.mistral.ai": providerID = "mistral"`.
- **Minimal Strictly-Additive Replacement**: Leave `upstreamModelCapabilityEntry` and `extractUpstreamModelCatalog` untouched for non-Mistral platforms (apply Mistral `capabilities` / `max_context_length` extraction only inside a Mistral-scoped wrapper/post-pass when fetching a Mistral account catalog, and fill only empty fields). Replace Hunk 1 with `+2 -0` (`case "api.mistral.ai": providerID = "mistral"`).

---

Continued in `sub2api-breaking-changes-audit-part2.md`.
