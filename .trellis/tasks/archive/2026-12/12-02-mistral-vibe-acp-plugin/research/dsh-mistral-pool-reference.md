# Research: Reference Analysis of `lili-luo/dsh-plugin-bundle/dsh-mistral-pool`

- **Date**: 2026-12-02
- **Source**: `https://github.com/lili-luo/dsh-plugin-bundle/tree/main/dsh-mistral-pool` (`v0.5.1`, inspected `README.md`, `package.json`, `lib/acp-runtime.js`, `lib/mcp-bridge.js`, `lib/direct-stream.js`, `lib/adapter.js`, `lib/index.js`, `lib/jsonrpc.js`, `lib/image-budget.js`).
- **Purpose**: Extract battle-tested Mistral ACP & Direct HTTP engineering patterns and evaluate what maps cleanly to a Sub2API Go plugin vs. where Sub2API differs from single-user DSH.

---

## 1. Key Findings: How `dsh-mistral-pool` Works

### 1.1 Dual-Mode Positioning (Important Contrast with Our Requirement)
- `dsh-mistral-pool` offers **ACP (`vibe-acp`)** and **Direct (`HTTP API`)**, but **does NOT inject `metadata.call_source: "vibe_code"`** in Direct mode.
- Instead, after `DIRECT_API_CUTOFF_MS` (`2026-12-01T00:00:00Z`), its Direct mode (`directKeyScope: "auto"`) restricts routing to `$30` Studio keys (`kind === "studio"`) and sends OpenAI Responses API requests directly to `POST https://api.mistral.ai/v1/responses` (via a local loopback proxy on `127.0.0.1:28401`).
- Its ACP mode uses only `$300` Vibe keys (`kind === "vibe"` or `faceUsd >= 100`) to draw from `vibe_budget`.
- **Takeaway for Sub2API**: Combining our Mode 1 (`metadata.call_source: "vibe_code"` HTTP injection + Mistral compatibility) with `dsh-mistral-pool`'s battle-tested Mode 2 (`vibe-acp` runtime) gives Sub2API both a zero-dependency low-latency Vibe HTTP lane AND an official-harness ACP lane.

### 1.2 Battle-Tested `vibe-acp` Isolation & Config Generation (`prepareRunnerVibeHome`)
`dsh-mistral-pool` solves three major `vibe-acp` server-safety and latency problems via per-session isolated `VIBE_HOME` (`runners/<tag>/vibe_home`) + empty `work/` `cwd`:
1. **Clean builtin tool disabling (no permission-dialog fighting)**:
   - Writes a custom agent (`agents/<name>.toml` with `safety = "yolo"`, `system_prompt_id = "<id>"`) + minimal `prompts/<id>.md`.
   - Sets `default_agent`, `bypass_tool_permissions = true`, `enable_auto_approve = true`, and:
     - When client sends no tools: `enabled_tools = ["__no_tools__"]` (completely disables `read_file`, `write_file`, `edit`, `bash`, `skill`).
     - When client sends tools (if MCP bridge is enabled): `enabled_tools = ["<serverName>_*"]` (allows only the session's loopback MCP tools via `run_typescript`).
   - Hardens Vibe config: `enable_subagents = false`, `enable_background_processes = false`, `include_project_context = false`, `include_prompt_detail = false`, `include_commit_signature = false`, `enable_telemetry = false`, `enable_update_checks = false`, `[experiments] enable = false`, `[session_logging] enabled = false, generate_titles = false`.
2. **Zero post-spawn config mutation & custom upstream/proxy support**:
   - Pre-writes `active_model`, `[[providers]]` (`api_base`, `api_key_env_var = "MISTRAL_API_KEY"`, `backend = "mistral"`, `preserve_api_base = true`), and `[[models]]` (`thinking`, `thinking_levels`, `supports_images`, `max_context_length`, `auto_compact_threshold`) directly in `config.toml` before spawning `vibe-acp`.
   - Scrubs child environment with an explicit allowlist (`CHILD_ENV_ALLOWLIST`: `PATH`, `HOME`, `TMPDIR`, proxy vars `HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`NO_PROXY` with `NO_PROXY` forced to include `127.0.0.1,localhost`, TLS CA vars), injecting only `VIBE_HOME` and `MISTRAL_API_KEY`. This maps directly to Sub2API's per-account `Proxy`!
3. **Exact `vibe-acp` Wire Details Verified from Code**:
   - `initialize`: `protocolVersion: 1`, `clientCapabilities: { fs: { readTextFile: false, writeTextFile: false }, terminal: false }`.
   - JSON-RPC stdio framing: NDJSON, hard `16 MiB` line/buffer cap (`MAX_LINE_BYTES`).
   - Exact `vibe-acp` JSON-RPC error codes *(Audit correction against official `vibe/acp/exceptions.py` rev `4f1f29be`: `dsh-mistral-pool` misclassified all `-31001` as transient 429; official `UsageLimitError` ALSO uses `-31001` with `error.data.reason == "usage_limit"` and optional `data.resetAt`, while `-32000` is strictly `UnauthenticatedError`)*:
     - `-32000`: `UnauthenticatedError` (auth failure)
     - `-31001` with `data.reason == "usage_limit"`: Vibe allowance exhausted (cool `"mistral:vibe"`, optional API fallback)
     - `-31001` without `data.reason == "usage_limit"`: Rate limit (`429` — do **not** mark Vibe budget exhausted)
     - `-31002`: `ConfigurationError` (inspect structured data/message to separate invalid key vs invalid model/config)
     - `-31003`, `-31004` (context window), `-31005` (refusal), `-31006`, `-31007` (>8-image cap / invalid request), `-31008`: terminal errors
   - Exact token accounting fields *(Audit correction against `vibe/acp/agent.py:1906`: `usage_update._meta` is session-cumulative, whereas `PromptResponse.usage` is prompt-local! Convert `PromptResponse.usage` by adding `promptStartBaseline` before monotonic reconciliation)*:
     - `session/update` (`sessionUpdate == "usage_update"`) → `_meta.promptTokens`, `_meta.completionTokens`, `_meta.cachedTokens` (session-cumulative).
     - `session/prompt` result → `usage.inputTokens`, `usage.outputTokens`, `usage.cachedReadTokens` (prompt-local).
   - Process hygiene: `live-pids.json` tracking + startup orphan reaping (`PPID === 1` matching `vibe-acp`), bounded concurrent requests & resident sessions (default soft cap `8`), tiered idle TTLs (`480s` main, `60s` under `< 1.5 GiB` free RAM, `45s` subagent, `0s` aux), recursive `chmod` fallback when cleaning read-only plugin caches in runner dirs.

### 1.3 Transparent Client Tool Calling Over ACP (`McpBridge` + `AcpTurn` + `[DSH_RELAY]`)
A key architectural technique in `dsh-mistral-pool`:
- Shares one in-process loopback Streamable-HTTP MCP server (`127.0.0.1:<ephemeral>/mcp/<tenantKey>`, 192-bit random Bearer token, constant-time compare, `4 MiB` body cap, `15s` SSE keepalive + `notifications/progress`).
- Passes `{ type: "http", name: serverName, url, headers: [Authorization] }` in `session/new` `mcpServers`.
- Renders a compact `<tools>` catalog telling the model exact `run_typescript` paths (`tools.mcp_<serverName>.<progName>(args)`), matching Vibe's deterministic `_mcp_naming.py` identifier rules.
- **Tool parking & transparent multi-step resumption**:
  - When `vibe-acp` calls an MCP tool, `AcpTurn.park()` holds the loopback MCP HTTP response open, waits `parkSettleMs` (`150ms`) to batch parallel tool calls, emits standard `tool_calls` to the caller, and finishes the current LLM step.
  - On the next incoming request for the same conversation (matching `fingerprint(system, tools, model, effort)` and `historyPrefixIntact` SHA-256 digests + trailing `role: "tool"` matching `pendingCalls`), `#deliverResults` resolves the parked MCP tool promises so `vibe-acp` seamlessly continues the same turn.
- **Surviving Vibe's hard 60s `run_typescript` timeout (`[DSH_RELAY]` + `dsh_await_result`)**:
  - If the external client takes `> 45s` to return the tool result, `McpBridge` replies to `vibe-acp` (NOT to the HTTP client!) with a `[DSH_RELAY]` notice instructing the model to immediately call `await_result({ call_id })`.
  - When `vibe-acp` calls `await_result`, `McpBridge` awaits the **existing** parked `call.result` promise without parking a new tool call — so the external HTTP client **never sees** `[DSH_RELAY]` or `await_result`!
  - **Trade-off**: Each 45s relay hop consumes an extra model turn on Vibe while waiting for a slow client tool, and parked turns are in-memory to one gateway process (multi-replica deployments without sticky LB will fall back to full session replay).

### 1.4 Direct HTTP & Billing Probe Findings
- **Direct mode (`direct-stream.js`)**: Uses Mistral's native stateless `POST /v1/responses`, mapping `reasoning.effort` (`off` omitted, `max` → `high`), streaming `response.reasoning_summary_text.delta` / `response.reasoning_text.delta` / `response.output_text.delta` / `function_call`, flushing unclosed tool calls at EOF, and checking image count (`20`, `pixtral*` `8`) + `20 MiB` base64 budget + `400` / `3051` reactive detection.
- **Error discipline (`index.js`)**: Separates plain `429` rate limits from quota-bearing `429`s (`insufficient|quota|credit|balance|exceeded`) so transient rate limits do not falsely mark accounts exhausted.
- **Billing probe gap in `dsh-mistral-pool`**: `dsh-mistral-pool` queried `/v1/billing/subscription` and `/v1/billing/usage` (which 404s) and missed `/v1/billing/budget` (verified in our earlier research from `docs.mistral.ai/api/endpoint/beta/billing` + `ggbdpq/magpie`). In Sub2API we should use `/v1/billing/budget` + `/v1/billing/subscription` instead.

---

## 2. What to Adopt vs. What NOT to Duplicate in Sub2API (Final Converged Architecture)

| Pattern from `dsh-mistral-pool` | Decision for Sub2API Plugin | Rationale |
| --- | --- | --- |
| Synthetic isolated `VIBE_HOME` + `config.toml` (`bypass_tool_permissions = true`, `enable_auto_approve = true`, `enabled_tools = ["sub2api_*"]`, `[[providers]]`, `[[models]]`) + explicit `session/request_permission` callback + `chmod u+rwx` crash-dir cleanup | **Adopt on Shared Worker Pool (`2×8`)** | Disables Vibe builtin tools cleanly, answers permission prompts deterministically (`allow_once` only for `run_typescript` / `search_tool_functions` / current bridge alias), and removes read-only plugin caches safely without touching host `HOME`. |
| Port `_mcp_naming.py` bijective tool-name codec (`acp-runtime.js:587-631`) + compact `<sub2api_tool_catalog>` (`:651-668`) + oldest-first 8-image pruning (`image-budget.js:60-68`) | **Adopt directly** | Prevents extra `search_tool_functions` LLM round-trips on fresh sessions, handles hyphenated tool names/collisions deterministically, keeps argument keys intact (quoted in `R1a`), and avoids hard `400` failures on `> 8` historical images while keeping ACP stdio text-only. |
| Bounded `stdin` writer, per-session `stdout` router, & redacted 8 KiB `stderr` diagnostic tail (`acp-runtime.js:1867-1905`) | **Adopt with backpressure** | Fixes `dsh`'s unbounded `jsonrpc.js:167` writes while draining `stderr` safely without leaking keys or prompts. |
| Loopback Streamable-HTTP `McpBridge` (`127.0.0.1:0`, 192-bit token, constant-time compare, `4 MiB` cap) — **WITHOUT** parked turns or `45s` `dsh_await_result` relays | **Adopt Bridge ONLY; CUT Parking & `45s` Relay** | Collects parallel tool calls (`5 ms` quiet / `25 ms` cap vs `dsh`'s `150 ms`), returns HTTP `tool_calls` immediately, and runs async `session/cancel + session/close + _session/delete` (`0` parked turns, `0` `45s` relays, `0` cross-request state). |
| Exact per-attempt usage & raw `402` error capture at Go Loopback Egress | **Improve over `dsh`** | Captures raw upstream `usage` and raw `402` subcodes (`2304` vs `2303`/`2309`) in Go before Vibe flattens them into `-31001`, plus maps `-31004` context overflow without penalizing accounts. |
| `dsh-mistral-pool`'s per-conversation child processes, `live-pids.json` (`PPID === 1`), `:28401` server, JSON key store, `<dsh_context>` user-side system prompt, & `/v1/billing/usage` | **Do NOT copy** | Replaced by shared `2×8` pool + Go Loopback Egress, OS process groups / Job Objects + `CloseOpenAIWSPool`, native `messages[0] (role: "system")` marker replacement, and official `/v1/billing/budget` + `/v1/billing/subscription`. |
