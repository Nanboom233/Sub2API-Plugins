# Stage 2 Reference: Exact Code Anchors, Wire Contracts, and Native Boundaries

Distilled authoritative reference for Stage 2 implementation (`implement.jsonl`) and verification (`check.jsonl`). Consolidates all actionable contracts from the larger archival reports (`design-census-and-exact-anchors.md`, `vibe-cli-native-prompt-controls.md`, `acp-bridge-and-hint-wire-facts.md`, `compliant-5item-harness-source.md`) so hook injection delivers every required fact with zero truncation.

## 1. Source Keys

- `P1`..`P4`: `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` .. `0004-gateway-forwarding.patch`
- `U:`: Applied Sub2API `v0.2.32` (`998890b2d8841464191cea06a297b27d39adb2f6`) file line numbers
- `V:`: Vibe `v3.2.0` (`4f1f29beb9586757b1015728913f842bfb1f9def`)
- `RT`: `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go`
- `ST`: `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go`

## 2. Vibe 3.2.0 Native Control Boundary (`messages[0]` Invariant)

Exhaustive 5-channel audit (`vibe-cli-native-prompt-controls.md`) proved:
1. CLI (`vibe/acp/entrypoint.py:44,83`): no flag to remove stock Core guidance, `file_system`, `self`, or discovery.
2. Env (`vibe/core/config/layers/environment.py:23,163`): no local ACP override for Core guidance/tools.
3. TOML/agent (`vibe/app_server/_runtime.py:2327,2356,2372`): hardcodes `guidance="stock"`, `file_system=FILE_SYSTEM`, programmatic mode enabled.
4. ACP RPCs (`vibe/acp/agent.py:671,1230,1336,1550`): no Core prompt control.
5. `system_prompt_id` (`vibe/app_server/_runtime.py:323,2301`, `harness/core/src/core/prompt/system.rs:60,73,89,150`): controls ONLY `## Use-case instructions` (placed BEFORE `Searchable connector groups: file_system / self / mcp_sub2api_*`).
6. `experimental_target_runtime` (`_target_runtime_session.py:450-471`) lacks MCP bridge support.

**Hard rule (`C-01`)**: Egress MUST NEVER edit `messages[0]`. Place catalog instructions solely in `<sub2api_tool_catalog>` (`P3:521`) inside Vibe's native `system_prompt_id` profile.

## 3. MCP Naming, Cold History, and Catalog Contracts (`R1.1`–`R1.3`)

- **Exact MCP namespace (`P3:449,453,455,509,510,512,514,535,536`)**:
  - `group := acpToolGroup(requestID)` (`P3:449,455,509`, `U:mistral_acp_mcp.go:120`) returns the complete connector group **`"mcp_sub2api_<12-hex>"`** (6 digest bytes = 12 hex chars; 24 chars for production UUIDs — ALREADY includes `"mcp_"`!).
  - `sess.mcpAlias = strings.TrimPrefix(group, "mcp_")` (`P3:512`) stores the 20-char bare MCP server alias **`"sub2api_<12-hex>"`** (WITHOUT `"mcp_"`, ALREADY includes `"sub2api_"`).
  - `wireByCaller := acpWireToolNames(tools, acpMaxMCPToolName-len(group)-1)` (`P3:460,497,514`, `U:mistral_acp_mcp.go:131,185`) returns `callerName -> wireName` using limit `64 - len(group) - 1` (`39` chars for UUID).
  - `initMCPState` (`P3:535`) stores the reversed map `sess.mcpTools[wireName] = callerName` (immutable after session setup, before `P3:1997`) and emits catalog routes `"tools." + group + "." + wireName` (`P3:510,536`).
  - Therefore: from `group`, the full TypeScript route is **`"tools." + group + "." + wireName`**; from bare `sess.mcpAlias`, the full TypeScript route is **`"tools.mcp_" + sess.mcpAlias + "." + wireName`** (both yield identical `tools.mcp_sub2api_<12-hex>.<wireName>`).
- **Cold history (`P4:68,312,508,527`, `U:mistral_acp.go:35,279,475,494`)**:
  - Cold sessions call `buildColdPrompt` with `turn.requestID` and `turn.tools`.
  - Compute `group := acpToolGroup(turn.requestID)` and `wireByCaller := acpWireToolNames(turn.tools, acpMaxMCPToolName-len(group)-1)` — identical group, 39-char UUID length limit, and direction (`callerName -> wireName`) to `initMCPState`.
  - Replace `\n<tool_calls>...` with `\n<historical_tool_call name="tools.<group>.<wireName>" id="..."><arguments>...</arguments></historical_tool_call>` (using `"tools." + group + "." + wireByCaller[record.name]`, or `name="<orig>" unavailable="true"` if not in `wireByCaller`).
  - Extend `mistralHistoryTagPattern` (`P4:68`) and `escapeMistralHistoryTags` (`P4:312`) to escape `<historical_tool_call>` and `<arguments>` tags too.
- **Native catalog (`P3:521`, `U:mistral_acp_mcp.go:192`)**:
  - Strengthen `<sub2api_tool_catalog>` to explicitly state built-in `bash`, `read_file`, `write_file`, `edit`, `tools.file_system.*`, `tools.self.*`, and `tools.client.*` are unavailable and all caller tools must run via `run_typescript` using `"tools." + group + ".<tool_name>(args)"` (i.e. `tools.mcp_sub2api_<12-hex>.*`).
- **Egress `tools[]` filter (`P3:116,138`, `U:mistral_acp_egress.go:110,132`)**:
  - When `callerHasTools == true`, keep ONLY `run_typescript` (drop `search_tool_functions` and all native schemas). When `callerHasTools == false`, delete `tools` and `tool_choice`. Never touch `messages[0]`.

## 4. Vibe 3.2.0 Wire Contracts for Streaming Bridge (`R1.4`) and Round-2 Warnings (`R1.5`)

### 4.1 `run_typescript` & Mistral SDK 3.5.0 Streaming Wire Rules
- Schema (`V:harness/core/src/core/features/programmatic_tool_calling/tools.rs:22`): sole required string field `code`, `additionalProperties: false`.
- Program wrapper (`V:.../code_mode/v8.rs:1828`): MUST define `async function main()` (bare top-level `await` fails after execution with missing `main`):
  - Single call: `async function main() { return await tools.mcp_<sess.mcpAlias>.<wire>(<canonicalJSONArgs>); }` (where `sess.mcpAlias` is the bare `sub2api_<12-hex>` server alias from `P3:512`, matching `"tools." + group + "." + wire`)
  - Multi-call (`parallel_tool_calls != false`): `async function main() { return await Promise.all([tools.mcp_<sess.mcpAlias>.<wire0>(<args0>), ...]); }` sorted by ascending tool `index`.
- Mistral SDK 3.5.0 required SSE fields (`S:completionchunk.py:24`, `completionresponsestreamchoice.py:43`, `toolcall.py:18`, `functioncall.py:20`; live-verified in `compliant-5item-live-eval.md` after missing metadata caused Vibe RPC `-32603`):
  - Top-level chunk: required `id`, `model`, `created`, `object: "chat.completion.chunk"`, `choices`.
  - Choice: required `index: 0`, `delta`, nullable `finish_reason` (`null` on intermediate delta, `"tool_calls"` on terminal choice).
  - Tool-call delta: explicit integer `index: 0`, non-empty `id`, `type: "function"`, `function: {name: "run_typescript", arguments: "<JSON {\"code\":...}>"}`.
  - Collector (`V:.../adapters/mistral.py:752,783`): keys by integer `index`, concatenates every nonempty `function.name` fragment and string `function.arguments` fragment, preserves `finish_reason: "length"` (`_tool_call_finish.py:74`).
- **Prefix-aware fragmented tool name rule**:
  - Build `callerToWire` by inverting `sess.mcpTools`, excluding reserved `"run_typescript"` and `"search_tool_functions"`.
  - Never reject a fragment prematurely when `c.arguments == ""` and `c.name` is a prefix of any key in `callerToWire`. Switch to `pass` and flush held tool-only frames immediately once any call matches a reserved name, or finishes name assembly (`c.arguments != ""`) without exact match, or has no prefix match in `callerToWire`.
- **Mixed text/reasoning + tool_call chunk split**:
  - `observeACPChunk` (`P3:2465`) ALWAYS runs FIRST on raw upstream bytes.
  - When a chunk during `undecided`/`bridging` carries BOTH text/reasoning (`content`, `reasoning_content`, or `role`) AND `delta.tool_calls` (or held terminal `finish_reason`), immediately forward a cloned text-only SSE frame (`tool_calls` removed, `finish_reason: null`) once in source order, and hold ONLY the cloned tool-only SSE frame (`content`/`reasoning_content` removed) in `held`. Fallback flushes `held` verbatim with zero duplicate text and zero dropped calls.
- **Strict `[DONE]` & `singleCall` rules**:
  - Finalize bridged `run_typescript` + `finish_reason: "tool_calls"` + preserved `usage` + `data: [DONE]\n\n` ONLY on a complete `data: [DONE]` marker with `finishReason != "length"`, `!(sess.singleCall && len(calls) > 1)`, and every call having exact declared name + valid JSON object arguments (via `mistralCanonicalJSON`, `P3:391`).
  - On EOF WITHOUT `data: [DONE]`: NEVER synthesize a bridged call or `[DONE]`; flush held raw frames without `[DONE]` and keep `errACPUpstreamTruncated` (`P3:314`).

### 4.2 Round-2+ Tool Error Wire Formats (`R1.5`)
- Provider serializer (`V:.../adapters/mistral.py:612`) sends only `{role: "tool", tool_call_id, name, content}` (string or `[{"type":"text","text":"..."}]`), omitting typed `outcome`/`isError`. ACP `tool_call_update` (`V:vibe/acp/session_updates.py:379`, `vibe/app_server/session.py:410`, `_session_api_projection.py:683`) has no pre-Round-2 arrival barrier or guaranteed ID equality with provider `tool_call_id`.
- Correlate ONLY the contiguous trailing `role: "tool"` block against the immediately preceding `role: "assistant"` message's `tool_calls` by `tool_call_id` + `name` (deduped via `step.hintedToolCallIDs` under `m.mu`).
- Three exact structured error classes:
  1. Direct native (`V:harness/core/src/core/tools/result.rs:23,93`): `call.name` not `"run_typescript"`/`"search_tool_functions"`; full JSON decode has `result.type == "error"` and `result.error.name` in `{"InvalidToolCall", "tool_denied", "permission_denied"}`.
  2. Nested `run_typescript` denial (`V:.../programmatic_tool_calling/execution.rs:516,528,532,727`): `call.name == "run_typescript"`; exact prefix `"run_typescript failed:"`; decode first JSON object via `json.NewDecoder` allowing only empty tail or tail starting with `"Calls, in order:"`; `name == "ToolError"`, `code` in `{"tool_denied", "permission_denied"}`, `tool` starts with `"tools.file_system."` or `"tools.self."` (never `"tools.mcp_sub2api_"`).
  3. Nested `run_typescript` `tools.client.*` (`compliant-5item-live-eval.md` S3b): same `"run_typescript failed:"` + `json.NewDecoder` + tail check; `name == "TypeError"` AND matched assistant `run_typescript` `code` argument contains `"tools.client."`.
- Append routing note naming `"tools.mcp_" + sess.mcpAlias + ".<tool_name>(args)"` (bare `sess.mcpAlias` = `sub2api_<12-hex>` with one `mcp_` prefix) ONLY to that `role: "tool"` message's `content` (string `\n\n<note>` or array text block), preserving original content and `tool_call_id`. Never edit `messages[0]` or user messages.

## 5. Keepalive, Timeouts, Downstream Consumers, and Build Anchors (`R2`–`R4`)

### 5.1 Reused Config & Helpers
- `anthropicNativeStreamInterval(s.cfg)` (`U:openai_gateway_anthropic_native_pump.go:170`): reads `Gateway.StreamDataIntervalTimeout` (`config.go:1187`, default `180s`, `0` disables). Reuse directly; do NOT add duplicate getters.
- `s.cfg.Gateway.StreamKeepaliveInterval` (`config.go:1192,2717`, default `10s`, `0` disables): effective cadence = `min(configured, idleInterval/2)` when both positive (`>= 1ns`), `0` when disabled.
- `OpenAIGatewayService.cfg` (`U:openai_gateway_service.go:475`) -> `mistralACPRuntime` (`P4:231`) -> `newMistralACPManager` (`P3:1036`).
- Shared HTTP header timeout (`HTTPUpstreamProfileDefault`, `P1:317`, `P3:204`) stays on `m.upstream.Do`; per-attempt body read idle timer starts AFTER headers in `serveChat` (`P3:285`), refreshed ONLY by that body's bytes.

### 5.2 Four Downstream Consumers & `: keepalive\n\n` Safety
- Raw Chat (`U:openai_gateway_chat_completions_raw.go:350,364,392,414,426`): pump resets on comments/blank lines; silent-refusal buffer (`openai_silent_refusal.go:44,110`) waits for semantic output, so starting keepalive ONLY after first semantic chunk avoids premature release and forwards comments cleanly after output starts.
- Responses via Chat (`U:openai_gateway_responses_chat_fallback.go:275`, `openai_gateway_cc_pipeline.go:342,393`): pump resets on comments/blank lines; extractor drops `:` lines (`openai_gateway_response_handling.go:1136,1178,1195`).
- Anthropic Messages via Chat (`U:openai_gateway_messages_chat_fallback.go:250`, same `scanCCStream`): pump resets; extractor drops comments.
- Mistral WebSocket bridge (`P4:2334,2358`, `U:mistral_http.go:1146,1170`): parser drops comments safely without false events; no line-pump timer.
- Account test (`P4:1168`, `U:account_test_service.go:3017`): drops non-`data:` lines, stops on `[DONE]`.

### 5.3 Exact Diagnostic, Cancellation, Resumed, and Direct-HTTP Anchors
- Windows exit boundary: `P2:1401` (`U:mistral_acp_proc_windows.go:175`) -> return unexported `acpExitCodeError` implementing `ExitCode() int` matching Unix `*exec.ExitError` (`P2:1191`). Avoid Unix-only `syscall.WaitStatus` in untagged `mistral_acp_runtime.go`.
- Worker close/read/write: `P3:1269` (`launchWorker` discarded `wait()`), `P3:1285` (empty unexpected-exit warn), `P3:1299` (stdin write replaced), `P3:1308` (`closeTransport`), `P3:1540,1545,1562,1586` (`read` missing `scanner.Err()`, JSON/ID causes).
- Early cancellation producers requiring `signals.recordCause(err)` BEFORE `cancelEmit`:
  1. Queue overflow: `P3:1676` (`applyUpdate`) -> `P3:1693` (`stepCancelLocked`)
  2. Close/shutdown: `P3:1769` (`stopForClose`), `P3:1308` (`closeTransport`), `P3:2332` (`manager.close`)
  3. Active-turn idle watchdog: `P3:1780` (`runTurn`)
  4. Physical failure & step end: `P3:2400` (`finishAttempt`), `P3:2222` (`finishStep`)
- RPC/Egress/Safe errors: `P3:897` (`acpRPCError.Error()`), `P3:189,243,254,257,312` (`serveChat` first-failure, non-200 body-read cause, `step.callerCtx`), `P4:1069,1080` (`mistralSafeTurnError` / `ctxErrorOf` -> `mistralRedactedError` with `Unwrap()`), `P1:611` (shared redactor).
- Pipe close & logs: `P4:751` (`mistralACPBody.Close()` closes `pr` before join), `P4:833,843,919,923,931` (`acpStreamWriter`, `response_id`, counters, caller-cancel `debug`).
- Unsolicited `cancelled` stop: check BEFORE frozen-batch emission at `P3:1826,1848` AND at final result `P3:1873` (`P4:767`).
- Resumed `tool_choice=required`/forced: `P4:650` (`mistralACPConfigHash` already hashes `toolChoice`); delete `toolSeen = true` at `P4:861` (`U:mistral_acp.go:828`).
- Direct HTTP `[DONE]` settlement: `P4:2071,2096,2113,2120` (`U:mistral_http.go:883,908,925,932`) — copy complete `[DONE]` frame into `pending` and set `n.terminal = io.EOF`; keep pre-marker `ReadLine` cancellation `errors.Is` intact.

### 5.4 Existing Test Reuse & Build Verification Anchors
- Zero conflicting assertions across all five flat suites (`RT`, `ST`, handler, repo, UI).
- Reuse `TestMistralACPFakeAgent` (`RT:123`; note `RT:49` skips shell fake on Windows), `TestMistralACPEgressFailures` (`RT:417`; preserves `RT:493`, `511`, `547`, `562`), `TestMistralACPMCPBatchAndResume` (`RT:568`), `TestMistralACPSessionReplyOrdering` (`RT:1597`), `TestMistralACPCallCancellation` (`RT:1617`), `TestMistralHTTPLanePayloadAndNormalizer` (`ST:177`; preserves `ST:224`), `TestMistralGatewayACPAndResponsesBridge` (`ST:563`; preserves `ST:603,609,649,675`).
- Note `RT:273`: fake emits unrelated failed tool update `t1`/`SyntaxError` on every prompt — must never fail a turn or trigger a hint.
- Build command (`scripts/build.py:158,162,317` splits `SUB2API_BUILD_PLATFORMS` on **whitespace**, never commas):
  - Parent combined build + tests: `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 scripts/build.py`
  - Standalone Mistral build + tests: `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 plugins/sub2api-mistral-provider/scripts/build.py`
