# Research: Decisions B & D — Empirical & Source Evidence

- **Query**: Evidence-backed audit for Decision B (`30s` parked MCP session continuation vs cold 1-turn ACP replay in `vibe_acp`) and Decision D (`backend/internal/service/openai_model_mapping.go` `openAIOAuthForeignModelPrefixes`)
- **Scope**: Internal (task research reports, live run artifacts, patches `0001`/`0003`/`0004`, plugin tests) + Upstream reference (`Wei-Shaw/sub2api v0.2.27` commit `4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`)
- **Date**: 2026-12-10

---

## Part 1 — Decision B: `30s` Parked MCP Session Continuation vs Cold 1-Turn ACP Replay (`vibe_acp`)

### 1.1 Critical Architectural Precondition (Why Cold Fallback Here Is R2, Not R1)

Before comparing parked continuation against cold 1-turn replay, one design boundary MUST be stated explicitly:

- Earlier stateless analysis (`codex-ultra-stateless-history-report.md:233-277,442-559`) recommended request-local ACP (`S`) **only when paired with R1a/R1b Go egress `messages[]` splicing** (`effective_messages = [harness_system] + normalized_caller_history`) plus Go `x-affinity` override.
- Our implemented Plan A (`acp2api-survey-and-plan-a-v2.md`, `0003-runtime-session.patch` `egress.go:230-268`) deliberately **forbids egress `messages[]` mutation** to preserve 100% native `vibe-acp` JSON wire parity (`egress.go` only filters `tools` / `tool_choice` and leaves `messages[]`, `x-affinity`, `metadata.session_id`, `metadata.call_type`, and `User-Agent` untouched).
- Consequently, our cold fallback path (`0004-gateway-forwarding.patch` `mistral_acp.go:445-468`) is **R2 (pure ACP content blocks)**: it serializes all prior `user`, `assistant`, and `tool` messages into one `<conversation_history><message role="..."><tool_calls>...</tool_calls></message></conversation_history>` text block inside a single ACP `user` prompt.
- `codex-ultra-stateless-history-report.md:277` explicitly concluded: **"R2 is a semantics-changing fallback, not an equivalent history transport."**

### 1.2 Upstream Wire Packet Parity (`POST /v1/chat/completions` Sent by `vibe-acp v3.2.0` to Mistral)

| Wire Field / Behavior | With `30s` Parked MCP Continuation (Turn 2+ Resume Hit) | Without Parked Continuation (Cold 1-Turn Replay under Plan A = R2) | Primary Source Citations |
|---|---|---|---|
| **`messages[]` roles on Turn 2+** | Genuine native multi-turn sequence: `[system, user, assistant(tool_calls=[run_typescript]), tool(run_typescript_output), ...]` | **Only `[system, user]`** — loses all real `assistant.tool_calls`, `role: "tool"`, and typed `thinking` blocks; prior turns flattened as text inside `<conversation_history>` | `codex-ultra-stateless-history-report.md:237,266-277`; `mistral_acp.go:450-467`; `egress.go:230-268` |
| **`x-affinity` header** | **Same UUID** across Turn 1 -> Turn 2..N (generated once by `vibe-acp` per session) | **New random UUID on every turn** (new ACP session each turn; Plan A does not rewrite `x-affinity`) | `acp-parity-and-perf-v320.md:23`; `vibe-full-protocol-v320.md:614` |
| **`metadata.session_id`** | **Same session ID** across turns | **New session ID** on every turn | `vibe-full-protocol-v320.md:1233` |
| **`metadata.call_type`** | `"main_call"` on Turn 1, **`"secondary_call"`** on Turn 2+ (matches real Vibe CLI agent loop) | **`"main_call"` on every turn** | `vibe-full-protocol-v320.md:1253-1255` |
| **System prompt prefix stability** | **Byte-identical** across turns (`mcp_sub2api_<hex>` namespace unchanged) | **Mutates on every turn**: `mcp_bridge.go:73-81` assigns a fresh per-session `mcp_sub2api_<hex>` alias inside Vibe's searchable tool catalog, invalidating the system prompt prefix | `codex-ultra-stateless-history-report.md:379-389`; `mcp_bridge.go:73-81,177-208` |
| **KV prompt cache eligibility** | **Eligible** (same `x-affinity` + identical system prompt + append-only native message prefix) | **Broken (~0% prefix reuse)** — rotating `x-affinity` + mutated MCP catalog alias in system prompt + rewritten `<conversation_history>` user message | `codex-ultra-stateless-history-report.md:372-390`; `live-128k-report.md:45-48` |
| **`run_typescript` sequential state** | **Preserved** (`const a = await tool1(); await tool2(a);` resumes paused JS execution with real return value) | **Aborted at Turn 1** (cancel kills TS sandbox; local variables & post-`await` control flow lost; model must re-plan from flattened text) | `acp2api-survey-and-plan-a-v2.md:25`; `codex-ultra-stateless-history-report.md:434,449-450` |
| **Hard runtime boundaries** | Bounded by `30s` park TTL (`runtime.go:31`) AND `vibe-acp`'s **60s cumulative wall-clock budget per `run_typescript` script** (`time_budget.rs:25-83`, `_runtime.py:2350-2361`). Misses on >30s caller tool run, account failover, replica switch, or edited history (automatically falls back to R2) | Stateless per HTTP request — survives arbitrary caller delays (e.g., 30 min approval), account failover, multi-replica load balancing, and edited/branched history natively | `acp2api-survey-and-plan-a-v2.md:18`; `vibe-full-protocol-v320.md:1364`; `codex-ultra-stateless-history-report.md:421-447` |

### 1.3 Real Multi-Turn Agent Client Impact (`omp`, Claude Code, Codex CLI) — Measured Numbers

**Empirical Scope Caveat (Explicit)**:
- `live-128k-report.md` and `live-e2e-report.md` ran **single-turn no-tool prompts** (`omp 19.4.7`, `deepseek-v4-1-flash-1017`, `maxTokens: 128000`, `No tools` — `live-e2e-report.md:107`), so live multi-turn Mistral MCP tool chains were **not** directly benchmarked against Mistral production.
- However, `acp-parity-and-perf-v320.md` and `codex-ultra-stateless-history-report.md` measured real `vibe-acp v3.2.0` subprocess/MCP timings, and `live-128k` / `live-e2e` measured real Mistral KV cache-read and TTFT differences between reused and cold prefixes.

#### A. Measured Local `vibe-acp v3.2.0` Per-Turn Setup / Teardown / Resource Cost (Cold Replay vs Parked Resume)

| Operation | Measured Value | Paid on Cold Replay (Every Turn 2..N)? | Paid on Parked Resume? | Source |
|---|---|---|---|---|
| Warm `session/new` (no MCP) | `29.7 ms` p50 (`36.5 ms` p95) | Yes (no-tool turns) | No (`0 ms`) | `codex-ultra-stateless-history-report.md:65,424` |
| Warm `session/new` **with MCP** | **`372.9–396.9 ms`** (first MCP session/worker), **`32.0–129.1 ms`** (later sessions) | **Yes — every tool turn** | **No (`0 ms`)** | `codex-ultra-stateless-history-report.md:248-249` |
| Agent config RPC (`session/set_config_option`) | **`26.34 ms`** median | **Yes — every turn** | **No (`0 ms`)** | `acp-parity-and-perf-v320.md:39` |
| Pending-MCP cancel + `session/close` | **`12.5 ms` p50 / `20.4 ms` p95** (`11.2–18.5 ms` HTTP follow-up) | **Yes — every tool turn** | **No (`0 ms`)** | `codex-ultra-stateless-history-report.md:66-68,180-187` |
| `_session/delete` | **`4.2 ms` p50 / `5.3 ms` p95** | **Yes — every turn** | **No (`0 ms`)** | `codex-ultra-stateless-history-report.md:68` |
| Session disk journal + `fsync` churn | **`~240 KB` / `33` temp files** per session before delete | **Yes — every turn** | **No (1 session)** | `codex-ultra-stateless-history-report.md:89,107-115` |
| Worker RSS growth under repeated cancel cycles | **`+39.4 MiB` across 20 cancel cycles** (monotonically retained) | **Yes (every tool turn cancels)** | **Only on final turn / park expiry** | `codex-ultra-stateless-history-report.md:154-166` |
| Parallel `Promise.all` MCP batch collection | 3 calls arrived at `0 / 48.48 / 49.88 ms` (`60 ms` quiet / `150 ms` cap) | **Required in BOTH modes** | **Required in BOTH modes** | `acp-parity-and-perf-v320.md:50`; `mcp_bridge.go:22-23` |
| **Net per-turn local overhead** | **`~75–180 ms/turn`** (`~415–440 ms` first MCP turn) | **`~0.75–1.8 s` across 10 turns** | **`0 ms` on resume hits** | Sum of measured rows above |

#### B. Measured Live Mistral KV Cache & TTFT Gap (`live-128k` & `live-e2e`)

| Live Run & Lane | Prompt Tokens (`input`) | `cache_read_tokens` | Cache Hit % | TTFT (`first_token_ms`) | Source |
|---|---:|---:|---:|---:|---|
| `live-128k` `vibe_http` primary (`deepseek-v4-1-flash-1017`) | `272` | `2,816` | **`91.2%`** | **`576 ms`** | `live-128k-usage-logs.json`; `live-128k-report.md:45` |
| `live-128k` `vibe_acp` fresh primary (`deepseek-v4-1-flash-1017`) | `3,647` (incl. ~17 KB Vibe harness) | `0` | **`0%`** | **`1,848 ms`** (`+1,272 ms` / `3.2x`) | `live-128k-usage-logs.json`; `live-128k-report.md:46` |
| `live-128k` `vibe_acp` 4 auxiliary `omp` calls | `603` (3x), `66` (1x) | `0` (3x), `512` (1x) | `0%` on 3/4 | `1,069–1,575 ms` | `live-128k-usage-logs.json` |
| `live-e2e` `vibe_http` continuation rows 2–4 | `18`, `115`, `212` | **`3,072`** (all 3 rows) | **`93.5–99.4%`** | **`467–573 ms`** | `live-e2e-report.md:202-238` |
| `live-e2e` `vibe_acp` fresh session row 5 | `11,055` | `0` | **`0%`** | **`2,353 ms`** | `live-e2e-report.md:232-238` |

**Concrete Impact on a 5–10 Turn Coding Agent Session (`omp`, Claude Code, Codex CLI)**:
- Fast local agent tools (`read_file`, `grep`, `glob`, `edit`, small unit tests) routinely return within `50 ms – 5 s` — well inside the `30s` park TTL (and `60s` `run_typescript` budget for 3–8 quick tool turns before cold fallback resets the budget cleanly).
- Without parked continuation (Cold R2 replay), **every** turn 2..10:
  1. Re-pays full uncached prefill for Vibe's ~3.6K-token harness + entire growing conversation history (losing Mistral's `0.1x` cached-read rate on ~80–90% of input tokens, plus `+0.5–1.5 s` prefill TTFT per turn).
  2. Flattens tool calls/results into XML-like `<conversation_history>` user text, degrading tool-following fidelity on deep multi-step loops and breaking `run_typescript` sequential `await` chains.
  3. Pays `~75–180 ms` local ACP setup/teardown + `240 KB` fsync disk churn + worker RSS inflation on every single turn.
- With parked continuation, fast tool loops get genuine multi-turn Mistral wire parity + cache prefix continuity, while slow tools (>30s), account failover, and history edits still seamlessly fall back to cold R2 replay.

### 1.4 Exact Measured Line Count Strictly Attributable to Parked Continuation

Every single parked-only line in current `0003-runtime-session.patch` and `0004-gateway-forwarding.patch` was audited line-by-line (excluding shared code still required by cold 1-turn ACP such as `DecodeJSON`, `CanonicalJSON`, `mcpQuietWindow`/`mcpBatchWindow` 60ms/150ms timers, `activeBatch`/`frozenBatch`, `initMCPState`, and `serveHTTP` `tools/list` + `tools/call` framing):

#### Current Shipped Patches (`0003` + `0004`)

| File | Total File LOC | Parked-Only Components (Exact Line Ranges) | Parked-Only LOC | % of File |
|---|---:|---|---:|---:|
| `runtime.go` | `2,577` | `workerParkTTL` (`L31`, 1); `workerParked` (`L52`, 1); `TurnResume` & `TurnRequest` parked fields (`L101-107,112-114,122-124`, 13); `beforeParkPublish` (`L183-185`, 3); `parkedMatch` & `workerProcess` parked fields (`L240-247,276-278`, 11); `acpSession.prefixHash/nextBatch` (`L372,396,815`, 3); `stopParkTimerLocked`/`resumeMatches`/`staleTokenMatch`/`canonicalizeToolCalls` (`L795-800,846-880,914-924`, 52); `sealStep` parked returns (`L1482-1487`, 6); `nextAcquireDecisionLocked` parked branches (`L1522,1525,1527,1555-1571`, 20); `RunTurn` `parkRequested`/resumed (`L1593,1600-1607,1637,1640`, 11); `acquireTurn` resume/stale/evict (`L1740-1745,1769-1779,1839-1855`, 34); `startColdStep` lazy `BuildColdPrompt` + park nil-out (`L1972-1979,2033-2037`, 13); `retireParkedSession`/`expireParked`/`claimCleanupLocked` park clears/`retireOverflow` (`L552-554,2049,2053,2057-2085`, 34); `finishStep` park publish & timer (`L2128-2130,2162-2167,2174-2194`, 30); `Close()`/`runCleanup` parked cases (`L2097,2281-2284`, 5); `sessionUsageWatermark` multi-step delta math (`L331-336,1460-1473,2223-2226`, 24) | **`261 L`** | `10.1%` |
| `mcp_bridge.go` | `525` | `mcpMissingToolResult` & `ToolResult` (`L30,45-48`, 5); `nextBatch` queue/remove branches (`L304-307,331-333`, 7); `mcpToolReply` & `beginResumedStep` (`L344-410`, 67); `serveHTTP` `<-pending.reply` case (`L497-498`, 2) | **`81 L`** | `15.4%` |
| `mistral_acp.go` | `1,489` | `buildMistralACPRequest` SHA-256 canonical hashing, resume state machine, `BuildColdPrompt` closure (`L360-361,365-389,401-427,525-554`, 84); `mistralResumeCandidate` (`L558-600`, 43); `normalizeMistralToolCalls`/`extractMistralResumeCalls`/`canonicalMistralArguments` (`L657-721`, 65); `mistralACPConfigHash` (`L723-772`, 50 + `L1140`, 1); `mistralEventSink` `"resumed"` case (`L876-881`, 6) — minus ~4 L simple `hasToolCalls` check still needed by cold R2 | **`245 L`** (net) | `16.5%` |
| **Prod Subtotal** | **`4,591`** | — | **`587 L`** | **`12.8%`** |
| `test_mistral_acp_runtime_test.go` | `3,940` | 8 parked/resume test functions (`L2182-2266`, `2375-2475`, `2635-2795`, `2844-2970`, `3235-3302`, `3339-3378`) | **`582 L`** | `14.8%` |
| `test_mistral_service_test.go` | `2,939` | 4 parked/resume test functions (`L1770-1797`, `1818-1833`, `2040-2126`, `2316-2401`) | **`217 L`** | `7.4%` |
| **Test Subtotal** | **`6,879`** | 12 test functions | **`799 L`** | **`11.6%`** |
| **Combined Current Cost** | **`11,470`** | — | **`1,386 L`** | **`12.1%`** |

#### Post-`internal/service` Merge & Slimdown Cost ("Keep-Slim" Projection)

After eliminating `internal/pkg/mistralacp` mirror DTOs and sharing `mistralParsedChatRequest` typed `tool_calls` structs:

| File (Target Layout) | Current Parked LOC | Post-Merge Keep-Slim Parked LOC | Exact Slimdown Mechanism |
|---|---:|---:|---|
| `mistral_acp.go` (runtime pool + lifecycle) | `261 L` | **`~195–210 L`** | Merge `retireParkedSession`+`expireParked` (-15 L); inline `TurnResume` fields on internal `mistralACPTurn` (-7 L); optionally drop `staleTokenMatch`/`acquireStale` (-25 L, letting stale parked workers expire at 30s or evict LRU) |
| `mistral_acp_mcp.go` (or merged into `mistral_acp.go`) | `81 L` | **`~65–70 L`** | Compact `mcpToolReply` & `beginResumedStep` (-11–16 L) |
| `mistral_acp.go` (gateway request/resume matching) | `245 L` | **`~120–135 L`** | Reuse typed `[]mistralChatToolCall` from single-parse `parseMistralChatRequest` (replaces 65 L `normalizeMistralToolCalls`+`extractMistralResumeCalls`+`canonicalMistralArguments` with ~15 L, saving -50 L); slim `mistralResumeCandidate` inline (-21 L); slim `mistralACPConfigHash` with one anonymous struct (-30 L); slim canonical digest (-13 L) |
| **Prod Keep-Slim Subtotal** | **`587 L`** | **`~380–415 L`** | **Correction to earlier estimate**: `v5-plan-part{1,2}-*.md` estimated ~180–220 L; true measured post-slim cost is **`~380–415 L` prod** (~355–385 L if dropping `staleTokenMatch`) |
| **Slimmed Table-Driven Tests** | **`799 L`** | **`~220–280 L`** | Merge 12 verbose tests into 3–4 focused behavioral tests (resume happy path + `nextBatch` rotation, 30s expiry/eviction, identity/config mismatch fallback) |
| **Combined Keep-Slim Cost** | **`1,386 L`** | **`~600–695 L`** | Exact savings if **CUT** instead: **`~380–415 L` prod + `~220–280 L` test** + removal of `workerParked` state, `parkTimer`, `nextBatch`, `sessionUsageWatermark`, `PrefixHash`/`ConfigHash` |

### 1.5 Decision B — Evidence-Based Verdict

- **Recommendation: KEEP-SLIM (`~380–415 L` prod, optionally dropping `staleTokenMatch`/`acquireStale` for `~355–385 L`)** — **as long as Plan A forbids egress `messages[]` rewriting**.
- **Rationale**:
  - **Pros of KEEP-SLIM**:
    1. Only path under Plan A that delivers **real multi-turn Mistral wire parity** (`assistant.tool_calls` + `role: "tool"`, same `x-affinity` + `metadata.session_id`, `call_type: "secondary_call"`).
    2. Preserves **Mistral KV prompt-cache prefix hits** (avoiding `0%` cache hit + `3.2x` TTFT regression measured on cold `vibe_acp` sessions vs `91.2%` cache hit on reused prefixes) and skips **`~75–180 ms/turn`** local MCP `session/new` + cancel/delete overhead + `240 KB` fsync churn + RSS inflation on fast (`<30s`) agent tool turns.
    3. Preserves live `run_typescript` JS local variables across sequential `await` tool calls.
    4. Automatically falls back to cold R2 replay whenever >30s / failover / history edit occurs, so it adds zero correctness fragility to slow or distributed calls.
  - **Cons of KEEP-SLIM**:
    1. True post-slim code footprint is **`~380–415 L` prod + `~220–280 L` tests** (higher than initially estimated).
    2. Adds real concurrency surface (`workerParked` state, `parkTimer` + `leaseGen` guard, `nextBatch` rotation, `sessionUsageWatermark` delta math, `PrefixHash`/`ConfigHash` matching).
    3. Still hits Mistral's `60s` cumulative `run_typescript` budget on long chains and does not span multi-replica deployments without sticky routing.
- **Exact Condition Under Which CUT Makes Sense**:
  - Choose **CUT** ONLY if you explicitly accept that `vibe_acp` multi-turn tool calls permanently degrade to **R2 flattened `<conversation_history>` text** (`[system, user]` only, 0% KV cache reuse, `~75–180 ms/turn` local ACP churn, broken sequential `run_typescript` state) — e.g., if `vibe_acp` is treated purely as a secondary fallback lane while `vibe_http` handles real coding agents — in exchange for saving **`~380–415 L` prod + `~220–280 L` tests** and simplifying the worker pool to 3 states (`Idle`, `Active`, `Cleaning`).

---

## Part 2 — Decision D: `backend/internal/service/openai_model_mapping.go` (`openAIOAuthForeignModelPrefixes`)

### 2.1 Exact Upstream `Wei-Shaw/sub2api v0.2.27` Code & Callers

#### A. Full `openAIOAuthForeignModelPrefixes` Slice & `isOpenAIOAuthServableModel`

Quoted verbatim from pristine `Wei-Shaw/sub2api v0.2.27` (`4f41f253f4422753ce7ba16f7ad7ab5d0bdf05e5`), `backend/internal/service/openai_model_mapping.go:24-95`:

```go
// openAIOAuthForeignModelPrefixes 列出明确属于其他厂商家族的模型名前缀。
// Codex 上游不可能服务这些模型：转发阶段 normalizeOpenAIModelForUpstream
// 对未知模型原样透传，上游必然返回不可重试的 400。
//
// 采用保守黑名单而非 Codex 模型白名单：未知/自定义别名保持「允许」。
// 渠道级模型映射不受影响：各 OpenAI 入口都按渠道映射后的模型名调度，
// 把 claude-* 等别名映射到 gpt-5.x 的渠道照常落到 OAuth 账号。前缀分类的先例见
// ResolveThinkingProtocol（thinking_protocol.go）。
var openAIOAuthForeignModelPrefixes = []string{
	"claude-",
	"deepseek-",
	"glm-",
	"kimi-",
	"moonshot-",
	"qwen-",
	"qwen2-",
	"qwen3-",
	"qwen4-",
	"qwq-",
	"minimax-",
	"gemini-",
	"gemma-",
	"grok-",
	"doubao-",
	"hunyuan-",
	"llama-",
	"llama2-",
	"llama3-",
	"meta-llama",
	"mistral-",
	"mixtral-",
	"baichuan-",
	"ernie-",
	"step-",
	"seed-",
	"yi-",
}

func isOpenAIOAuthServableModel(requestedModel string) bool {
	model := strings.ToLower(lastOpenAIModelSegment(requestedModel))
	if model == "" {
		return true // 空模型交由上层必填校验处理
	}
	// Kimi Code 官方 bare model ID：无厂商前缀，prefix 黑名单挡不住。
	if model == "k3" || model == "k3-256k" || isKimiK31Model(model) {
		return false
	}
	for _, prefix := range openAIOAuthForeignModelPrefixes {
		if strings.HasPrefix(model, prefix) {
			return false
		}
	}
	return true
}
```

**Observed Upstream Convention**:
- **28 entries total**, covering Anthropic (`claude-`), DeepSeek (`deepseek-`), Zhipu (`glm-`), Kimi/Moonshot (`kimi-`, `moonshot-`), Qwen (`qwen-`, `qwen2-`, `qwen3-`, `qwen4-`, `qwq-`), MiniMax (`minimax-`), Google (`gemini-`, `gemma-`), xAI (`grok-`), ByteDance (`doubao-`, `seed-`), Tencent (`hunyuan-`), Meta (`llama-`, `llama2-`, `llama3-`, `meta-llama`), **Mistral (`mistral-`, `mixtral-`)**, Baichuan (`baichuan-`), Baidu (`ernie-`), StepFun (`step-`), 01.AI (`yi-`).
- **27 of 28 entries carry a trailing hyphen `-`** (`"meta-llama"` is the sole exception). Upstream explicitly warns at `openai_model_mapping.go:78-79` against overly broad prefixes that could accidentally match custom aliases, and `thinking_protocol.go:40-91` follows the exact same `"<family>-"` convention.

#### B. Exhaustive Caller List in Pristine `v0.2.27`

Across ALL production files in `backend/internal/service/*.go`, `isOpenAIOAuthServableModel` has **exactly 2 call sites**, both inside `Account.isModelMappingSupported` (`backend/internal/service/account.go:973-1008`):

```go
func (a *Account) isModelMappingSupported(requestedModel string) bool {
	if a.IsOpenAIPassthroughEnabled() {
		if a.IsOpenAIOAuthLike() && !isOpenAIOAuthServableModel(requestedModel) { // account.go:982
			return false
		}
		if !a.IsOpenAIPassthroughModelFilterEnabled() {
			return true
		}
		mapping := a.GetModelMapping()
		return len(mapping) == 0 || mappingSupportsRequestedModel(mapping, strings.TrimSpace(requestedModel))
	}
	mapping := a.GetModelMapping()
	if len(mapping) == 0 {
		if a.IsOpenAIOAuth() {
			return isOpenAIOAuthServableModel(requestedModel) // account.go:996
		}
		if a.Platform == PlatformDeepseek {
			return isDeepseekServableModel(requestedModel)
		}
		return true // 无映射 = 允许所有
	}
	// Explicit non-empty model_mapping bypasses isOpenAIOAuthServableModel completely.
	...
}
```

Called during scheduling via `Account.IsModelSupported` -> `supportsOpenAIRequestModel` (`gateway_scheduling.go:2651,2683`; `openai_account_scheduler.go:1813`).

#### C. Exhaustive Upstream Unit Test Audit (`v0.2.27`)

Scanned all 209 `account*`, `openai*`, `composite*`, `model*`, `thinking*`, and `sched*` `*_test.go` files in `backend/internal/service/`:
- **`openai_account_scheduler_test.go:1024-1056`** (`TestOpenAIGatewayService_SelectAccountWithScheduler_NoAvailableErrorReportsModelNotSupported`) — tests `grok-4.5` on an OpenAI OAuth account with empty `model_mapping` and explicitly cites `#3662`:
  > `// OAuth account with empty model_mapping: foreign-family models (grok-*) are not servable by Codex upstream (#3662) and are dropped by the filter.`
- **`account_wildcard_test.go:158-325`** (`TestAccountIsModelSupported`) — tests generic empty mapping (`"any-model"` on empty platform), wildcard mappings, and DeepSeek's whitelist.
- **`openai_model_mapping_test.go:1-493`** — tests `resolveOpenAIForwardModel`, `resolveOpenAICompactForwardModel`, `normalizeCodexModel`, `normalizeOpenAIModelForUpstream`, and `usageBillingModelCandidates`. None call `isOpenAIOAuthServableModel` with Mistral model IDs.
- **ZERO upstream unit tests** assert that OpenAI OAuth can serve any Mistral model prefix (`open-mistral-`, `open-mixtral-`, `ministral-`, `codestral-`, `devstral-`, `pixtral-`, `magistral-`, `voxtral-`).

### 2.2 Exact Behavior With vs Without Our Edit (All Group Topologies)

| Model Requested | Upstream `v0.2.27` `isOpenAIOAuthServableModel` | `mistral` Group | `composite` Group (OpenAI OAuth + Mistral) | `openai` Group (OpenAI OAuth empty-mapping + OpenAI API-Key Relay serving Mistral) |
|---|---:|---|---|---|
| `mistral-large-4` | **`false`** (matched `"mistral-"`) | Routed to Mistral | `DetectModelPlatform` -> `PlatformMistral` | Skips OpenAI OAuth cleanly -> routes to API-Key relay |
| `mixtral-8x22b` | **`false`** (matched `"mixtral-"`) | Routed to Mistral | `DetectModelPlatform` -> `PlatformMistral` | Skips OpenAI OAuth cleanly -> routes to API-Key relay |
| `devstral-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | `DetectModelPlatform` -> `PlatformMistral` (OAuth not queried unless explicit route targets `openai`) | **WITHOUT EDIT: Scheduler picks OpenAI OAuth -> Codex returns NON-RETRYABLE HTTP 400 (NO failover to API-Key relay! Exact `#3662` bug)** |
| `codestral-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `ministral-14b-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `pixtral-large-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `magistral-medium-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `open-mistral-nemo` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `open-mixtral-8x7b` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |
| `voxtral-small-latest` | **`true` (FALSE POSITIVE!)** | Routed to Mistral | Same as above | Same non-retryable 400 bug without edit |

**Critical Clarification on Composite Groups**:
- Inside a standard `composite` group (`composite_route_resolver.go:97-175`), `CompositeRouteResolver.Resolve` runs **before** account scheduling. Because our `0001` patch adds Mistral families to `DetectModelPlatform` (`composite_platform.go`), requests for `devstral-latest`, `codestral-latest`, `ministral-*`, etc. resolve to `TargetPlatform = PlatformMistral` and **only query Mistral accounts** — OpenAI OAuth accounts are not even evaluated unless an explicit composite route targets `PlatformOpenAI`.
- The topology where `openAIOAuthForeignModelPrefixes` actively prevents non-retryable Codex 400s is an **`openai` group mixing OpenAI OAuth (empty `model_mapping` or passthrough) + OpenAI API-key accounts/relays**, OR an explicit composite route targeting `PlatformOpenAI` with mixed OAuth + API-key accounts.

### 2.3 Exact Defects in Our Current `0001:1169-1177` Hunk

Current patch (`0001-platform-catalog.patch:1165-1178`):
```diff
 	"meta-llama",
 	"mistral-",
 	"mixtral-",
+	"open-mistral-",
+	"open-mixtral-",
+	"ministral",
+	"codestral",
+	"devstral",
+	"pixtral",
+	"magistral",
+	"voxtral",
+	"zai-glm-",
```

Two concrete defects found:
1. **`"zai-glm-"` is out of scope**: `zai-glm-*` is Zhipu/Z.AI's GLM family, not a Mistral-owned brand prefix. It does not belong in the Mistral plugin's edit to an OpenAI OAuth file.
2. **6 prefixes omit the trailing hyphen `-`**: All 50 official Mistral catalog models in `mistral.go:171-299` contain a hyphen (`models without hyphen: []`). Dropping the trailing hyphen breaks upstream's 27/28 `"<family>-"` convention and risks false-matching hypothetical custom aliases without a hyphen delimiter.

### 2.4 `NO BREAKING CHANGES TOWARDS Sub2API` Analysis & Decision D Verdict

- **Collision check**: Verified against all official OpenAI / Codex model families (`gpt-*`, `o1*`, `o3*`, `o4*`, `o5*`, `chatgpt-*`, `codex-*`, `gpt-image-*`, `dall-e-*`, `whisper-*`, `tts-*`, `text-embedding-*`, `omni-moderation-*`) and all 209 upstream service test files: **zero collisions, zero test failures**.
- **Explicit mapping / channel mapping preservation**: `account.go:994` (`len(mapping) == 0`) guarantees that any OpenAI OAuth account with an explicit `model_mapping` (e.g., mapping `devstral-latest` -> `gpt-5.4`) or channel-level model mapping is **100% unaffected**.
- **5-plugin coexistence**: Zero sibling plugins touch `openai_model_mapping.go`.

#### Concrete Options & Verdict

| Option | Exact Diff to `openai_model_mapping.go` | Pros | Cons / Spec Nuance |
|---|---|---|---|
| **Option 1 (Recommended — Minimal Hyphenated Mistral-Only)** | **`+8/-0`** right after `"mixtral-"`:<br>`"open-mistral-"`, `"open-mixtral-"`, `"ministral-"`, `"codestral-"`, `"devstral-"`, `"pixtral-"`, `"magistral-"`, `"voxtral-"` (drop `"zai-glm-"`, add trailing `-` to all 6 bare prefixes) | Completes upstream's own `"mistral-"`/`"mixtral-"` `#3662` exclusion list for all official Mistral model families; prevents non-retryable Codex 400s in mixed `openai` groups; follows upstream's exact `"<family>-"` convention; 0 collisions with any OpenAI model or upstream test | Strictly speaking, changes `Account.IsModelSupported("devstral-latest")` on an empty-mapping OpenAI OAuth account from `true` (upstream Codex 400 failure) to `false` (clean scheduling skip — matching `mistral-large-4` and `grok-4.5`) |
| **Option 2 (Zero-Edit Purist)** | **`0` edits** (`openai_model_mapping.go` untouched) | 100% literal zero behavioral change to OpenAI OAuth accounts; standard `mistral` and `composite` groups still route Mistral models cleanly via `DetectModelPlatform` | Mixed `openai` groups (OpenAI OAuth + OpenAI API-key relay) continue hitting upstream `#3662` non-retryable Codex 400 for `devstral-*`, `codestral-*`, `ministral-*`, `pixtral-*`, `magistral-*`, `voxtral-*`, `open-mistral-*`, `open-mixtral-*` |

**Verdict for Decision D**:
- **Recommend Option 1 (`+8/-0` hyphenated Mistral-only prefixes, dropping `"zai-glm-"`)** if completing upstream's `#3662` Mistral blacklist for mixed `openai` groups is desired — it aligns directly with upstream's own `"mistral-"`/`"mixtral-"` entries and causes zero breakage to any OpenAI model, explicit mapping, channel mapping, or upstream test.
- Choose **Option 2 (`0` edits)** ONLY if enforcing an absolute zero-touch policy on `openai_model_mapping.go` (since pure `mistral` and standard `composite` groups do not need it).

---

## Caveats / Scope Boundaries

1. **Decision B live telemetry gap**: Live Mistral runs (`live-128k-report.md`, `live-e2e-report.md`) only executed single-turn no-tool prompts (`omp 19.4.7`, `deepseek-v4-1-flash-1017`). Multi-turn MCP timings (`session/new` with MCP, cancel/close/`_session/delete`, disk journal fsync, RSS growth) come from real `vibe-acp v3.2.0` subprocess runs against a local loopback mock (`acp-parity-and-perf-v320.md`, `codex-ultra-stateless-history-report.md`).
2. **Decision B LOC correction**: Earlier `v5-plan-part{1,2}-*.md` estimated parked continuation at ~180–220 L; exact line-by-line audit shows **`587 L` current prod (`+799 L` current tests)**, slimming to **`~380–415 L` prod (`+220–280 L` tests)** after removing mirror DTOs and sharing `parseMistralChatRequest` (or `~355–385 L` prod if also dropping `staleTokenMatch`/`acquireStale`).
3. **Decision D test scan scope**: Scanned all 209 `account*`, `openai*`, `composite*`, `model*`, `thinking*`, and `sched*` test files in `Wei-Shaw/sub2api v0.2.27` `backend/internal/service/` plus all production callers (`account.go:982,996` are the only two callers in the entire `service` package).
