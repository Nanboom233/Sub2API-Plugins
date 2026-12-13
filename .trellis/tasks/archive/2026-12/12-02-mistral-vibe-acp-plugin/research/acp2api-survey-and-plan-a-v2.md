# Research & Final Design Record: ACP-to-API Comparative Survey, `vibe-acp v3.2.0` Harness Findings, & Codex-PASS Slim Plan A (v2.2)

- **Date**: 2026-12-06
- **Status**: User-Approved & Codex Sign-Off **PASS**

---

## 1. Upstream `mistral-vibe v3.2.0` (`4f1f29be`) Root-Cause Discovery

1. **Rust Built-In Tools Remain Exposed on the Wire Despite `enabled_tools`**:
   - In `mistralai/mistral-vibe@v3.2.0` (`vibe/core/tools/manager.py:148-160`, `vibe/app_server/_runtime.py:2160-2376`, `vibe/app_server/_unified_permissions.py:112-123`), `enabled_tools = ["sub2api_*"]` filters only Python `ToolManager.available_tools`.
   - Rust Core (`RustToolSettings`) still injects `read_file`, `write_file`, `edit`, and `bash` into the top-level `tools` array on `POST /w/<cap>/v1/chat/completions`, while `_rust_tool_modes` sets their runtime approval mode to `deny` (`approvalSource: "never"`, emitting no `session/request_permission`), and ACP `session/new` `mcpServers` are hardcoded to `exposure="programmatic"` (callable only via `run_typescript`).
   - Consequently, coding clients (`omp`, Claude Code, Roo) whose prompts ask to run `bash` or `write` induce the model to call the visible top-level `bash`/`write_file` schema first, hitting Vibe's internal `policy-denied` error and wasting a full 100K+ token turn.
2. **Deprecated Agent Profile Keys & Profile Discovery Lifecycle**:
   - `safety` and `bypass_tool_permissions` in `agents/*.toml` are ignored as config warnings in Vibe 3.2.0 (`docs.mistral.ai/mistral-vibe/cli/configuration-reference`).
   - Each `session/new` constructs a fresh `AgentManager` & `AgentRegistry` (`_runtime.py:1810-1816`, `manager.py:90-92`, `registry.py:324-360`) that scans all `agents/*.toml`, and `_session_config_cache.py:96-99` + `prompts/__init__.py:76-85` reloads custom `prompts/*.md`. With strictly 1 session per worker (cleanup completed before returning to idle), maintaining a single active hashed `prompts/p_<hash>.md` + `agents/a_<hash>.toml` per worker (removing the previous hashed file on hash change) supports `A -> B -> A` cleanly with zero refcounts and zero 16-entry LRU overhead.
3. **60-Second Programmatic Tool Calling Budget**:
   - Vibe enforces a 60-second cumulative wall-clock budget per `run_typescript` execution (`time_budget.rs:3-15, 69-71`, `_runtime.py:2356-2360`). Parking holds an idle `30s` resource-retention TTL without claiming to reset Vibe's 60s program clock; if a resumed program hits `ProgramBudgetExceeded`, terminal cleanup runs and subsequent turns recover via thinking-free cold replay.

---

## 2. Comparative Survey of Peer ACP-to-API Gateways

- **Stateful Session + Parked Loopback MCP `tools/call`**: `neprel/acp2api`, `anyrobert/cursor-api-proxy`, `Nanako0129/acp-gateway`, `lili-luo/dsh-plugin-bundle` (`dsh-llm-antigravity-acp`, `dsh-mistral-pool`), `kw-175/pi-mistral-pool`, `ANierbeck/pi-mistral-bridge`, `jiangxingfan1-coder/Open-Agent-API`.
  - Holds the loopback MCP `tools/call` HTTP request open while returning `finish_reason: "tool_calls"` to the HTTP caller, then resumes the exact same ACP prompt when the next HTTP request supplies `role: "tool"` (delivering real tool outputs back into `run_typescript`, enabling both `Promise.all` parallel batches and sequential `await a(); await b();` chains).
- **Combined With Surgical `egress.go` Dead-Tool Filtering (Plan A)**:
  - Because `vibe-acp` already routes `POST /w/<cap>/v1/chat/completions` through local Go `serveEgress`, filtering `"tools"` via `gjson` + `sjson` (retaining only `"run_typescript"` and `"search_tool_functions"` when caller tools exist, or deleting `"tools"` and `"tool_choice"` when caller sent no tools, after `json.Valid` verification) removes Vibe's policy-denied built-ins structurally while keeping `messages`, `metadata`, headers, and native `X-Affinity` untouched.

---

## 3. Codex-PASS Slim Implementation Contract (v2.2)

1. **`model_rate_limit.go` & `mistral.go` Nil Guards**:
   - Guard `if a != nil && a.Platform == PlatformMistral` at `model_rate_limit.go` (`isModelRateLimitedWithContext`, `GetModelRateLimitRemainingTimeWithContext`), plus defensive `a == nil` returns in `resolveMistralAccountPolicy` and `resolveMistralLaneState`.
2. **`mistral_http.go` `ThinkChunk` Fixes (1A + 1B + 1C) & Single-Marshal Content Pass**:
   - **1A**: In `mistralCCResponseNormalizer.normalize`, preserve the SSE frame (`role`, `index`, `finish_reason`, `usage`, `[DONE]`) while deleting `"content"` from `delta` whenever `content` is scalar `""` or an array with empty non-thinking text (`text.Len() == 0`), preventing `@mariozechner/pi-ai` (`omp`) from splitting one turn's reasoning into two `thinking` blocks.
   - **1B + 1C + Single-Marshal**: `sanitizeMistralContentChunks` returns `(parts, isArr, dirty)` without pre-marshaling; image pruning (`>8`) mutates `parts` and sets `dirty = true`; shared non-assistant writeback (`role != "assistant" && isArr && dirty`) marshals `parts` once (covering `system`, `user`, and `tool` image arrays). For `assistant`, run after `cleanCalls` (`hasToolCalls := len(cleanCalls) > 0`):
     - When `!allowThinking`: drop only `type == "thinking"` and empty `type == "text"` (`text == ""`), preserving other `ContentChunk` types (`image_url`, `reference`, `file`, etc.).
     - When `allowThinking`: drop empty `type == "text"` parts; if 1 non-empty `ThinkChunk` exists, preserve its full outer object (`signature`, `closed`, etc.) verbatim at index `0` without duplicating `reasoning_content`; if `>=2` `ThinkChunk`s exist, merge inner subchunks into 1 leading `ThinkChunk` at index `0` without attaching invalidated `signature`s; if `0` `ThinkChunk`s exist and `scalarThinking != ""`, prepend 1 leading `ThinkChunk`. Marshal `parts` at most once.
3. **`mistralacp/egress.go` Surgical `tools`-Only Filter**:
   - Move panic failure recording inside `stepPhysical` (`defer stepPhysical.Done()` outermost).
   - Read `POST /w/<cap>/v1/chat/completions` body up to `(32<<20)+1` bytes, validate `readErr == nil && len(rawBody) <= 32<<20 && json.Valid(rawBody)`, filter `"tools"`/`"tool_choice"` via `gjson` + `sjson`, and update `ContentLength`.
4. **`mistralacp/{runtime.go, mcp_bridge.go}` + `service/mistral_acp.go` Single-Session Parked Continuation**:
   - Remove `maxSessionsPerWorker = 32`, `Manager.slots`, `worker.sessions`, `setupMu`, `promptMu`, `promptRefs`, and `Manager.endpoints`.
   - Under `Manager.mu`, each `workerProcess` owns `state` (`workerIdle | workerActive | workerParked | workerCleaning | workerRetired`), `cur *sessionBinding`, `leaseGen uint64`, `parkedAt`, `parkTimer`, and single-active `activePromptID`/`activeAgentID`, coordinated via `m.availCh` and `m.wg` (reserving `m.wg.Add(1)` under `Manager.mu` *before* spawn, maintaining continuous ownership across demand eviction -> cleanup -> reuse, and actively cleaning `workerParked` workers in `Manager.Close()`).
   - Route `/mcp/<worker.cap>` via `w.currentEndpoint()` (snapshot under lock, constant-time Bearer token check). `McpBridge` uses `batchFrozen` under `e.mu` (`60ms` quiet / `150ms` deadline when `maxCalls == 0`; immediate freeze + `IsError: true` rejection of simultaneous extras when `maxCalls == 1`), routing post-freeze arrivals to `nextBatchQueue` and rotating `nextBatchQueue -> activeBatch` on Resume *before* releasing previous batch replies.
   - Resume requires exact match on `Target.AccountID`, `ConfigHash` (`AccountID`, `MistralQuotaConnectionKey`, `Model`, `Thinking`, `MaxOutputTokens`, `Temperature`, `TopP`, `ParallelToolCalls`, `ToolChoice`, `System`, canonical `Tools`), inline single-pass `PrefixHash`, and canonical `expectedCalls` (`ID`, `Name`, canonical `Arguments`, no duplicate `tool_call_id`s); emits bookkeeping-only `Event{Kind: "resumed"}` (`s.toolSeen = true`, without setting `ready`/TTFT/SSE so Step 2 `402/2304` `LaneAPIHTTP` fallback stays available).
   - Per-step settlement keeps `stepDisconnect(gen)` armed through `sealStepAttempts(gen)` + `stepPhysical.Wait()`, advances `reportedUsage = max(reportedUsage + stepPhysical, cumulativeACPUsage)` so lagging ACP notifications never double-bill, and at both parking and terminal entries under `Manager.mu` separates loss of ownership (`w.state != workerActive || w.leaseGen != gen || w.cur != capturedBinding` -> return without touching `w.cur` or `m.wg`) from still-owning cleanup (`w.leaseGen++`, `w.state = workerCleaning`).
   - Cold fallback strips historical `<thinking>` blocks in `normalizeMistralACPRequest` and removes `"without inspecting return values"` from `<sub2api_tool_catalog>`.
