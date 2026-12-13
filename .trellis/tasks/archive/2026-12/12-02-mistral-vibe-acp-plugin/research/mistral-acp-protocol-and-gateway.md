# Research: Mistral ACP (`vibe-acp` / Agent Client Protocol) Architecture and Sub2API Integration Analysis

- **Date**: 2026-12-03
- **Scope**: External primary sources (`mistralai/mistral-vibe` `v3.2.0` rev `4f1f29be`, ACP Registry `agentclientprotocol/registry`, ACP protocol specs, live `v3.2.0` Darwin ARM64 benchmarks).

> [!IMPORTANT]
> **Architecture Convergence Note**: Earlier exploratory notes in §2.3 & §4.2–4.3 discussing per-account `vibe-acp` worker processes and cross-request turn parking are **historical background only** and are superseded by the final converged `design.md`:
> 1. **Shared `2×8` Worker Pool + Go Loopback Egress (`/vibe-egress/v1`)**: Workers hold only a dummy loopback token; Go injects real per-account `api_key`, `base_url`, and `HTTPUpstreamProfileLongStream` proxy routing per `(workerGen, harnessSessionID)`.
> 2. **Static Secret-Marker System Prompt + Static Agent TOMLs**: One static marker prompt file + finite static `agents/m_<model>__t_<thinking>.toml` files per worker; Go Loopback Egress replaces the marker in `messages[0] (role: "system")` with the caller's exact system prompt (+ compact tool catalog).
> 3. **100% Request-Local ACP Sessions**: One fresh ACP session per HTTP request (with speculative `session/new` during account scheduling + per-worker startup prewarm + request-unique `sub2api_<reqID>` MCP alias), immediately returning `tool_calls` (`5 ms` quiet / `25 ms` cap) and asynchronously running `session/cancel + session/close + _session/delete` (`0` parked turns, `0` cross-request session caches, `0` plaintext session files after cleanup).

---

## 1. What Mistral ACP (`vibe-acp`) Actually Is

Directly verified from `mistralai/mistral-vibe/main/vibe/acp/entrypoint.py`, `vibe/acp/agent.py`, `vibe/acp/auth.py`, and `agentclientprotocol/registry/main/mistral-vibe/agent.json`:

- **`vibe-acp` is a local Agent Client Protocol (ACP) subprocess, NOT a remote Mistral HTTP endpoint.**
  - Registry ID: `mistral-vibe`, command: `vibe-acp` (`vibe.acp.entrypoint:main`).
  - Official standalone prebuilt archives are distributed on GitHub Releases for `linux-x86_64`, `linux-aarch64`, `darwin-x86_64`, `darwin-aarch64`, and `windows-x86_64` (also installable via `uv tool install mistral-vibe`).
- **Transport**: **JSON-RPC 2.0 over stdio only** (UTF-8, newline-delimited JSON, one message per line on `stdin`/`stdout`; logs on `stderr`).
  - ACP Streamable HTTP (`POST/GET /acp` + SSE with `Acp-Connection-Id`) is still a draft RFD. Any HTTP/network access to `vibe-acp` requires a bridge wrapping the stdio subprocess (e.g., `vacp_bridge`, `aclientp-bridge`, `acp-http-adapter`).
- **Billing Attribution**: Mistral officially confirmed that third-party tools driving `vibe-acp` via ACP remain billed to **`vibe_budget`** after the 2026-12-01 policy change (provided Vibe holds a Vibe-plan credential).

---

## 2. Authentication & Multi-Account Isolation

Verified directly from `vibe/acp/entrypoint.py` and `vibe/acp/auth.py`:

1. **No JSON-RPC API-key auth method**: `AcpAuthController.authenticate()` only implements `browser-auth` and `browser-auth-delegated`. There is no `authenticate { methodId: "api-key", apiKey }` RPC.
2. **Environment-variable injection**:
   - Credential resolution order: `MISTRAL_API_KEY` process env → OS keyring (`ai.mistral.vibe`) → `$VIBE_HOME/.env`.
   - Passing `MISTRAL_API_KEY=<account_api_key>` in the spawned subprocess environment short-circuits keyring/dotenv lookup.
3. **Mandatory `VIBE_HOME` isolation for multi-account gateways**:
   - `vibe-acp` reads and **mutates** `$VIBE_HOME/config.toml` when `session/set_config_option` changes `model` or `thinking` (`vibe/acp/agent.py`: `session.app_server.resources.config.write_model(...)`).
   - Session journals and logs are persisted under `$VIBE_HOME/logs/session/`.
   - Therefore, a multi-account gateway MUST spawn each account's `vibe-acp` worker with:
     - Dedicated isolated `VIBE_HOME` (e.g. temp/per-account directory),
     - Explicit `MISTRAL_API_KEY` from the selected Sub2API account,
     - Sanitized inherited `VIBE_*` env vars (stripping e.g. `VIBE_BYPASS_TOOL_PERMISSIONS` so host env cannot leak permissions).

---

## 3. ACP Wire Protocol & Lifecycle (`vibe/acp/agent.py`)

Minimal JSON-RPC 2.0 flow over stdio:

1. **`initialize`** (client → agent):
   - Sends `protocolVersion: 1`, `clientCapabilities` (keep empty `{}` when Sub2API does not provide fs/terminal/elicitation), `clientInfo`.
   - Returns `agentInfo` (`@mistralai/mistral-vibe`), `agentCapabilities` (`loadSession`, `image`, `embeddedContext`, `mcp.http: true`, `mcp.sse: false`, `sessions: close/list/fork`), `authMethods`.
2. **`session/new`** (client → agent):
   - Params: `cwd` (must be an isolated empty directory on server), optional `mcpServers` (stdio or streamable-http), `additionalDirectories`.
   - Returns `sessionId`, `modes`, and `configOptions` (live `model` list, per-model `thinking` levels, `mode`, `agent`).
   - **Important**: `vibe-acp` **ignores** any session-level `systemPrompt` parameter; it uses Vibe's own system prompt (configurable only via `$VIBE_HOME/config.toml` `system_prompt_id` + `$VIBE_HOME/prompts/<id>.md`).
3. **`session/set_config_option`** (client → agent):
   - `configId: "model"` → sets active model alias (writes to `$VIBE_HOME/config.toml`).
   - `configId: "thinking"` → sets reasoning level (`off`, `low`, `medium`, `high`, `xhigh`, `max`).
   - `configId: "mode"` / `max_turns` / `max_tokens`.
4. **`session/prompt`** (client → agent):
   - Params: `sessionId`, `prompt: [{ type: "text", text: "..." }, ...]` (supports text and image content blocks).
   - **Streaming notifications (`session/update`, agent → client)**:
     - `agent_thought_chunk` → reasoning deltas
     - `agent_message_chunk` → assistant text deltas
     - `tool_call` / `tool_call_update` → Vibe's internal tool activity
     - `usage_update` → context occupancy (`used`, `size`), optional `cost`, cached read tokens (session-cumulative; multi-turn reuse must compute per-turn deltas)
   - **Agent → Client requests**: `session/request_permission` (MUST be answered or the turn stalls!).
   - **RPC Result**: `PromptResponse { stopReason: "end_turn" | "cancelled" | "max_tokens" | "max_turn_requests", usage }`. Text is delivered exclusively via `session/update` notifications, not in the final RPC result.
5. **`session/cancel` / `session/close`**: Interrupt active turn or close session.

---

## 4. Critical Engineering Constraints & Architectural Trade-offs for Mode 2 in Sub2API

Integrating `vibe-acp` into Sub2API (a static `CGO_ENABLED=0` Go API gateway often deployed in minimal Linux containers) introduces five major design constraints:

### 4.1 Security & Tool Isolation on Server Host (CRITICAL)
- `vibe-acp` is a **coding agent** with built-in shell (`bash`), file read/write, edit, and search tools.
- On a shared gateway host, allowing Vibe's builtin tools to execute would expose the Sub2API server filesystem and shell to API callers!
- **Required mitigations**:
  - Run `vibe-acp` with an isolated empty `cwd` and isolated `VIBE_HOME`.
  - Disable builtin tools via `$VIBE_HOME/config.toml` / `VIBE_DISABLED_TOOLS` / `VIBE_ENABLED_TOOLS`.
  - Advertise empty `clientCapabilities: {}` on `initialize`.
  - Unconditionally reject (`reject_once`) any `session/request_permission` callback in stateless LLM-proxy mode (Note from `@juanbenjumea/pi-vibe-acp`: `reject_once` alone does not prevent pre-approved tools; explicit tool disabling + empty `cwd` / OS isolation are required).

### 4.2 Stateless HTTP LLM Gateway vs Stateful ACP Agent (Tool Calling & Multi-Turn)
Clients calling Sub2API on `/v1/chat/completions`, `/v1/messages`, or `/v1/responses` expect stateless HTTP requests carrying full `messages[]`, arbitrary `system` prompts, and optional client-executed `tools[]`.

Three distinct integration models exist for Mode 2:

| Architecture Option | How It Works | Pros | Cons / Limits |
| --- | --- | --- | --- |
| **2A. Local `vibe-acp` Chat/Reasoning Bridge (No Client Tools)** | Sub2API spawns/pools local `vibe-acp` (isolated `VIBE_HOME` + `MISTRAL_API_KEY`), disables Vibe builtin tools, translates OpenAI/Anthropic/Responses prompt → `session/prompt`, streams `agent_thought_chunk`/`agent_message_chunk` → SSE, maps `usage` to Sub2API billing. | Official Mistral harness (safest against Mode 1 policy tightening); clean Go stdlib implementation (JSON-RPC over `os/exec` stdio); no server shell/file exposure. | Cannot natively execute arbitrary client `tools[]` (OpenAI tool_calls); Vibe injects its own agent prompt (custom system prompt can only be appended or configured via `system_prompt_id`); requires `vibe-acp` binary on host/container; cold start ~2.5–6.5s & ~160–280 MB RAM per warm process. |
| **2B. Local `vibe-acp` + Loopback MCP Tool Bridge** (pattern from `@anierbeck/pi-mistral-bridge`) | Same as 2A, plus a per-session loopback HTTP MCP server (`127.0.0.1`, bearer token) exposing client `tools[]` to `vibe-acp`, parking MCP calls to emit OpenAI `tool_calls` and resuming on the next HTTP turn. | Supports client-side function calling over ACP. | High complexity (stateful turn suspension across stateless HTTP calls); hits Vibe's **hard 60-second** per-tool timeout; multi-replica Sub2API breaks affinity; Mistral policy on tool-gated provider mode is still ambiguous (`pi-mistral-bridge` ADR-0002). |
| **2C. External ACP Bridge / Remote ACP Backend (or Native ACP Endpoint)** | Sub2API delegates ACP calls to a configured external ACP-HTTP bridge URL (or exposes an inbound ACP route backed by account-selected `vibe-acp`), avoiding bundling `vibe-acp` inside minimal Sub2API containers. | Keeps Sub2API container minimal and static; decouples Python/Vibe runtime lifecycle & sandboxing from Go binary. | Requires users to run a sidecar/bridge (or configure `vibe-acp` path); ACP Streamable HTTP is still a draft spec with no single universal wire format. |

### 4.3 Runtime Provisioning & Resource Footprint
- **Binary dependency**: Sub2API ships as a single `CGO_ENABLED=0` Go binary; `vibe-acp` is an external executable (standalone release binary from `mistralai/mistral-vibe` or `uv tool install mistral-vibe`). It will **not** exist inside stock scratch/alpine Sub2API Docker images unless installed or configured via path / sidecar / auto-download.
- **Latency & Memory**: Measured on Vibe 3.1.5 (`pi-vibe-acp`):
  - Cold start (`spawn` + `initialize` + `session/new` + `set_config_option`): **~2.5–6.5 seconds**.
  - Warm process memory: **~160–280 MB** per resident `vibe-acp` process.
  - Process shutdown: ~1.45s (`session/cancel` + grace window + process-group kill).
- **Pooling**: A bounded process/session pool (e.g., keyed by account ID + isolated `VIBE_HOME`, with idle eviction and process-group teardown on cancel/shutdown) is necessary to avoid paying 3–6s cold-start penalty on every request while bounding RAM.

### 4.4 Usage Accounting & Official Error Codes (`vibe/acp/agent.py` & `vibe/acp/exceptions.py`, rev `4f1f29be`)
- **Different coordinate baselines (critical)**:
  - `session/update` (`sessionUpdate == "usage_update"`, `_meta.{promptTokens,completionTokens,cachedTokens}`) reports **session-cumulative** totals.
  - `PromptResponse.usage` (`{inputTokens,outputTokens,cachedReadTokens}`) subtracts the prompt-start totals inside `vibe/acp/agent.py:1906` and is therefore **prompt-local**!
  - Callers MUST record `promptStartBaseline` and convert `PromptResponse.usage` into session coordinates (`promptStartBaseline + promptUsage`) before taking monotonic max and computing per-HTTP-step deltas.
- **Official `vibe-acp` JSON-RPC error codes (`vibe/acp/exceptions.py`)**:
  - `-32000`: `UnauthenticatedError` (authentication failure, NOT generic quota exhaustion).
  - `-31001`: Shared by `RateLimitError` AND `UsageLimitError`! Distinguish via structured `error.data.reason`: `data.reason == "usage_limit"` (with optional `data.resetAt`) indicates exhausted Vibe allowance, whereas `-31001` without `reason == "usage_limit"` is a temporary rate limit.
  - `-31002`: `ConfigurationError` (distinguish invalid API key vs invalid model/config).
  - `-31003`..`-31008`: Terminal request/turn errors (`-31004` context window exceeded, `-31005` refusal, `-31007` invalid request including the >8-image cap, `-31008` invalid params/state).

---

## 5. Sources

- Official `mistralai/mistral-vibe` ACP source:
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/vibe/acp/entrypoint.py`
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/vibe/acp/agent.py`
  - `https://raw.githubusercontent.com/mistralai/mistral-vibe/main/vibe/acp/auth.py`
  - `https://github.com/mistralai/mistral-vibe/blob/main/docs/acp-setup.md`
- Official ACP spec & registry:
  - `https://raw.githubusercontent.com/agentclientprotocol/registry/main/mistral-vibe/agent.json`
  - `https://agentclientprotocol.com/protocol/transports`
  - `https://agentclientprotocol.com/rfds/streamable-http-websocket-transport.md`
- Real-world `vibe-acp` bridges & spikes:
  - `https://pi.dev/packages/@juanbenjumea/pi-vibe-acp`
  - `https://pi.dev/packages/@anierbeck/pi-mistral-bridge`
  - `https://github.com/developing-today-forks/opencode/issues/1709`
  - `https://docs.mistral.ai/vibe/code/use-vibe-in-other-ides`
