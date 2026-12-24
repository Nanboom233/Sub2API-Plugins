# Research: Mistral stream interruption and hidden tool rounds

- Query: Correlate OMP partial Chat Completions streams with Mistral ACP, direct HTTP, tool denial, and version history.
- Scope: Mixed. Read-only source and history review, with existing local log research.
- Date: 2026-12-24, Asia/Shanghai.
- Owner: `trellis-research`. The coordinator owns deployment correlation and any repair plan.

## Findings

### The observed route changes the diagnosis

OMP uses `POST /v1/chat/completions`, with `api: openai-completions` and `stream: true`.
The local provider uses `deepseek-v4-1-flash-1017` and effort `max`.
See `omp-mistral-custom-logs-and-sessions.md:103`, `:113`, and `:348` in this research directory.

The inspected Mistral profile sends ordinary Chat requests through raw Chat Completions.
The prior report's ordinary Responses and WebSocket findings therefore do not explain this route.
See `P4:2438` and `U:backend/internal/service/openai_gateway_chat_completions.go:173`.

The decisive results are:

1. Sub2API defines the exact interruption message in its shared stream-read classifier.
   A failed ACP pipe and a failed direct HTTP stream can both reach that classifier.
2. ACP creates UUID chunk IDs. Direct HTTP preserves upstream chunk IDs.
   UUIDs support ACP attribution, but do not prove it without the upstream ID format or lane record.
3. ACP forwards text and thoughts from all internal Vibe rounds into one caller response.
   Internal tool failures can remain invisible as caller `toolCall` blocks.
4. Vibe v3.2.0 exposes native filesystem tools through code mode while the plugin's allowlist makes runtime execution deny them.
   This gives a concrete `tool_denied` path that does not require an OMP tool failure.
5. The plugin permits six physical upstream attempts per step with caller tools, or three without them.
   A later internal round can exceed this limit after partial output.
6. Current direct HTTP normalization does not add a second thinking block when usable thinking already exists in `content`.
   The seven duplicate-ThinkChunk failures predate the earliest retained full plugin commit.

These are source results. No matching remote server log establishes which failure ended an observed OMP turn.

### Source identity and citation keys

`P1` through `P6` identify the current plugin patches at commit `63031facf40c55e688a5d408c5c561d25e99d54f`.
Numbers after each key identify patch lines, including diff headers.

| Key | Repository path |
| --- | --- |
| P1 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` |
| P2 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` |
| P3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` |
| P4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` |
| P5 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` |
| P6 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` |

`U:` identifies applied Sub2API source. Paths start at its repository root.
The base is tag `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6`.
All six patches applied successfully in an isolated temporary checkout.

`V:` identifies official Mistral Vibe source at tag `v3.2.0`, commit `4f1f29beb9586757b1015728913f842bfb1f9def`.
The plugin pins Vibe `3.2.0` at `P2:38`.
The source review does not establish the binary version on the remote server.

External source references:

- [Sub2API base source](https://github.com/Wei-Shaw/sub2api/tree/998890b2d8841464191cea06a297b27d39adb2f6).
- [Mistral Vibe source](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).

The review inspected these source groups:

| Files | Purpose |
| --- | --- |
| `U:backend/internal/service/openai_stream_read_error.go` | Stable client error classification. |
| `U:backend/internal/service/openai_gateway_chat_completions_raw.go` | Actual Mistral caller stream reader. |
| `U:backend/internal/service/openai_raw_stream_truncation.go` | Terminal signals and pre-output failover. |
| `U:backend/internal/service/openai_gateway_chat_completions.go` | Protocol routing and other Chat stream readers. |
| `U:backend/internal/handler/openai_chat_completions.go` | Error response after forwarding failure. |
| `U:backend/internal/handler/openai_gateway_handler.go` | SSE and JSON error writers. |
| `U:backend/internal/service/mistral_acp.go` | Synthetic chunks, UUIDs, pipe failure, and final output. |
| `U:backend/internal/service/mistral_acp_runtime.go` | Worker, updates, internal attempts, and permissions. |
| `U:backend/internal/service/mistral_acp_egress.go` | Physical model calls, filtering, and stream failure. |
| `U:backend/internal/service/mistral_acp_mcp.go` | Caller tool catalog and complete MCP calls. |
| `U:backend/internal/service/mistral_http.go` | Direct HTTP request and response normalization. |
| `V:vibe/app_server/_runtime.py` | Effective Core tool catalog and runtime approval modes. |
| `V:vibe/acp/agent.py`, `V:vibe/acp/session_updates.py` | ACP prompt execution, event output, and permission decisions. |
| `V:harness/core/src/core/tools/resolved/program.rs` | Tools visible through `run_typescript` and discovery. |
| `V:harness/core/src/core/tools/execution/batch.rs`, `V:harness/core/src/core/turn.rs` | Tool results and subsequent model rounds. |
| `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_local_actions.py` | Runtime `tool_denied` results. |

### Empirical evidence and its limits

All report paths in this table are relative to this research directory.

| Observation | Source | Meaning |
| --- | --- | --- |
| At least 29 distinct exact interruption events. | `omp-mistral-custom-logs-and-sessions.md:319` | A recurring failure exists across retained sessions and recent logs. |
| All 22 retained interruptions contain partial thinking, zero recorded usage, and no structured tool call. | `omp-mistral-custom-logs-and-sessions.md:196` | A stream started, then failed before a usable caller tool or final usage record. |
| Ten contain thinking and text. | `omp-mistral-custom-logs-and-sessions.md:200` | Multiple output types can occur before failure. |
| One sequence is `T7083,X107,T2021,X74,T2664,X38,T501`. | `omp-file-and-failure-inventory.md:302` | One caller turn can contain several thought/text transitions. |
| Durations range from 9.822 to 193.249 seconds. Median: 48.0745 seconds. | `omp-mistral-custom-logs-and-sessions.md:206` | One fixed request duration does not explain all events. |
| A failed thought describes `tool_denied` after a successful caller `bash` result. | `omp-mistral-custom-logs-and-sessions.md:470` | Model text alone cannot identify the failed tool layer. |
| All 17,028 recorded caller tool calls have matched results and consistent IDs, names, and arguments. | `omp-mistral-custom-logs-and-sessions.md:18` | A recurring persisted caller ID defect is not visible. |
| Seven duplicate-ThinkChunk failures date to December 6–7. | `omp-file-and-failure-inventory.md:249` | These records need historical server and adapter versions. |
| No matching local live Sub2API or Vibe server log exists. | `local-sub2api-mistral-logs.md:11` | Remote host evidence remains necessary. |

The representative UUID is `uuid_004`.
Its session entry is `[OMP_SESSIONS]/-Code-O-omp-plugins/session_004.jsonl:505`.
The report preserves the projection at `omp-mistral-custom-logs-and-sessions.md:257`.
The matching application warning is `[OMP_LOGS]/omp.2026-12-24.91627.log:794`.

The caller compatibility flags include both thinking representations and Mistral tool IDs:

```yaml
requiresThinkingAsText: true
requiresMistralToolIds: true
mistralReasoningContentParts: true
reasoningContentField: reasoning_content
thinkingFormat: openai
neutralizeDeepseekSpecialTokens: true
streamMarkupHealingPattern: dsml
```

See `omp-mistral-custom-logs-and-sessions.md:123`.
These caller settings do not establish which server mode handled a request.

### 1. Exact error origin and client output

#### The shared classifier owns the exact message

The exact production literal occurs at `U:backend/internal/service/openai_stream_read_error.go:85`.
It returns code `upstream_stream_read_error` and message `Upstream response stream was interrupted`.
The Mistral patches do not define this literal.

The classifier has three stable results:

| Cause | Code and message | Source |
| --- | --- | --- |
| Clean EOF before a terminal signal | `upstream_stream_truncated`. `Upstream response stream ended before completion`. | `U:backend/internal/service/openai_stream_read_error.go:74` |
| Recognized HTTP/2 stream text | `upstream_http2_stream_error`. `Upstream HTTP/2 stream failed`. | Same file, `:80` |
| Other read cause | `upstream_stream_read_error`. `Upstream response stream was interrupted`. | Same file, `:85` |

The typed wrapper retains its cause through `Unwrap` at `U:backend/internal/service/openai_stream_read_error.go:36`.
The client message deliberately omits that cause.

The production Chat Completions paths that use this classifier are:

| Path | Trigger and result | Source |
| --- | --- | --- |
| Raw Chat, after output | Missing terminal signal plus read failure returns a typed stream error. | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:499`, `:519` |
| Raw Chat, before output | The same cause enters an HTTP 502 failover body. Retry and final error policy apply. | Same file, `:514`. `U:backend/internal/service/openai_raw_stream_truncation.go:95` |
| Chat caller with Responses upstream, synchronous stream reader | A scanner error without caller cancellation returns the typed error. | `U:backend/internal/service/openai_gateway_chat_completions.go:1326` |
| Chat caller with Responses upstream, asynchronous stream reader | An event reader error without caller cancellation returns the typed error. | Same file, `:1409` |
| Chat caller with buffered Responses stream | A qualifying buffered read error creates a classified failover error body. | Same file, `:908`, `:927`, `:943` |

The first two paths cover the current Mistral route.
The other paths explain why this message is not specific to Mistral or ACP.
The image handlers also use this classifier, but do not explain the observed Chat request.

#### A failed ACP pipe becomes a Chat SSE error

ACP creates an `io.Pipe` at `P4:977`, `U:backend/internal/service/mistral_acp.go:944`.
After partial output, `produce` closes its writer with the safe turn error.
See `P4:921`, `U:backend/internal/service/mistral_acp.go:888`.
An output-context abort during a write can instead close it with `Mistral ACP stream interrupted`.
See `P4:843`, `U:backend/internal/service/mistral_acp.go:810`.

The raw Chat scanner reads that pipe and retains its non-EOF error.
It detects the missing terminal signal and returns the typed stream error.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:419` and `:499`.

The handler calls `ensureOpenAIStreamReadErrorResponse` after forwarding fails.
See `U:backend/internal/handler/openai_chat_completions.go:491`.
The helper selects HTTP 502 classification and a streaming-aware error writer.
See `U:backend/internal/handler/openai_gateway_handler.go:4570`.

For an open Chat stream, the writer attempts this frame:

```text
event: error
data: {"error":{"type":"upstream_error","code":"upstream_stream_read_error","message":"Upstream response stream was interrupted"}}

```

JSON field order can differ.
See `U:backend/internal/handler/openai_gateway_handler.go:4540` and `:4551`.
The handler then returns. It does not add `finish_reason` or `[DONE]`.
The existing HTTP status remains 200 after stream headers have reached the client.
If the client connection has failed, the error frame can also fail to reach it.

The helper skips a separately committed error response.
That flag differs from ordinary stream header commitment.
See `U:backend/internal/service/ops_upstream_context.go:58` and `:82`.

The raw terminal tracker accepts `[DONE]`, a usage object, or a nonempty `finish_reason`.
See `U:backend/internal/service/openai_raw_stream_truncation.go:42` and `:67`.
Thus this classification requires failure before all those terminal signals.
An idle timeout without a terminal signal also reaches the generic read-error classification.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:445` and `:499`.

Caller write failure, `context.Canceled`, and `context.DeadlineExceeded` take the client-aborted path.
They do not automatically produce this upstream truncation failure.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:371`, `:383`, and `:490`.

#### UUIDs support ACP attribution but do not prove it

ACP constructs `turn.requestID` with `uuid.NewString()`.
See `P4:360`, `U:backend/internal/service/mistral_acp.go:327`.
It places that value in the envelope `id` and every synthetic delta.
See `P4:736`, `P4:852`, and `U:backend/internal/service/mistral_acp.go:703`, `:819`.
The final chunk uses the same ID at `P4:950`, `U:backend/internal/service/mistral_acp.go:917`.

Direct HTTP keeps the top-level upstream `id`.
Its normalizer only updates `choices` in the response envelope.
See `P4:2146`, `P4:2164`, and `U:backend/internal/service/mistral_http.go:958`, `:976`.
The raw Chat layer changes model and compatibility fields, without replacing the envelope ID.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:410`.

A direct upstream or another proxy can also supply UUIDs.
The combination of UUIDs, alternating output, and hidden tool-denial text strongly fits ACP.
Only a lane record or a known upstream ID contract can make that attribution conclusive.

The logged ACP `request_id` is a different identifier.
`sealStepLocked` copies the last nonempty physical upstream request ID into the turn result.
See `P3:1740`, `U:backend/internal/service/mistral_acp_runtime.go:996`.
The failure log uses that result field, not the synthetic UUID.
See `P4:919`, `U:backend/internal/service/mistral_acp.go:886`.
Do not require a direct UUID match in that log field.

### 2. Hidden ACP rounds and tool denial

#### One caller response can contain several internal completions

The internal sequence is:

1. Vibe processes `session/prompt` through its app server and forwards its events.
   See `V:vibe/acp/agent.py:950` and `:898`.
2. Tool execution produces success or failure messages inside the Vibe turn.
   Completed batches return `ContinueTurn` at `V:harness/core/src/core/tools/execution/batch.rs:478`.
3. Core adds those messages to context and requests another completion, unless a Core stop limit applies.
   See `V:harness/core/src/core/turn.rs:858` and `:885`.
4. ACP projects assistant text and reasoning into message and thought chunks.
   See `V:vibe/acp/session_updates.py:225`, `:349`, and `:354`.
5. The plugin maps those chunks to `text` and `reasoning` updates.
   See `P3:1637`, `U:backend/internal/service/mistral_acp_runtime.go:893`.
6. The plugin emits every queued update as `content` or `reasoning_content`, under the same caller UUID.
   See `P3:1834`, `P4:857`, and `U:backend/internal/service/mistral_acp_runtime.go:1090`, `U:backend/internal/service/mistral_acp.go:824`.

This mechanism can produce `T,X,T,X,T` inside one caller response.
The transition pattern alone does not prove the number of physical completions.
A model can also alternate output types within one completion.

Internal tool events update names and metadata. They do not become caller function deltas.
See `P3:1629`, `P3:1660`, and `U:backend/internal/service/mistral_acp_runtime.go:885`, `:916`.
Caller function calls come from complete calls accepted by the session MCP endpoint.
See `P3:686`, `P3:722`, and `U:backend/internal/service/mistral_acp_mcp.go:357`, `:393`.
Therefore, a native Vibe tool can fail without an OMP `toolCall` block.

#### The plugin's actual runtime configuration

The plugin passes `sub2api_*` to `prepareACPHome`.
See `P3:1141`, `U:backend/internal/service/mistral_acp_runtime.go:397`.
The generated configuration includes:

```toml
enable_builtin_models = false
enable_model_catalog = false
enable_connectors = false
enable_pr_monitoring = false
enabled_plugins = []
enabled_tools = ["sub2api_*"]
outside_workdir = "deny"
enable_subagents = false
enable_background_processes = false
include_project_context = false
output_limit_retries = 0
enable_telemetry = false
enable_update_checks = false
[experiments]
enable = false
[session_logging]
enabled = false
generate_titles = false
```

See `P3:1174`, `U:backend/internal/service/mistral_acp_runtime.go:430`.
The config does not write `disabled_tools`.
It isolates HOME, VIBE_HOME, XDG paths, and the working directory.
It directs normal proxy traffic to loopback port 1, with loopback exceptions for local endpoints.
See `P3:1208`, `U:backend/internal/service/mistral_acp_runtime.go:464`.

#### Confirmed source conflict: visible native filesystem tools receive runtime denial

The `enabled_tools` filter does not remove Core's native filesystem schema in Vibe v3.2.0.
The complete trace is:

| Step | Source evidence |
| --- | --- |
| The Vibe ToolManager applies the `sub2api_*` global allowlist. Native `read_file`, `write_file`, `edit`, and shell names do not match. | `V:vibe/core/tools/manager.py:173` |
| The app server builds `available_tools` from that filtered manager. | `V:vibe/app_server/_runtime.py:2140` |
| Core still receives `file_system=FILE_SYSTEM` and the platform command environment. | Same file, `:2372` and `:1998` |
| `FILE_SYSTEM` explicitly enables filesystem support. | `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_file_tools.py:34` |
| Core adds filesystem tools to the programmatic group, including discovery descriptors and routes. | `V:harness/core/src/core/tools/resolved/program.rs:54`, `:156`, and `:331` |
| Runtime approval modes derive from the filtered names. Missing source tools become `deny`. | `V:vibe/app_server/_runtime.py:2553`, `:3477` |
| Native source mappings include filesystem read, write, edit, and bash. | `V:vibe/app_server/_unified_permissions.py:123` |
| The runtime returns a failed tool action with code `tool_denied` for deny mode. | `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_local_actions.py:1800` |

The model can therefore discover or call `tools.file_system.read_file`, `write_file`, `edit`, or `bash` through `run_typescript`.
The runtime denies those native tools under this configuration.
The plugin's egress filter removes top-level native tool definitions, but retains code mode and its prompt inventory.
See `P3:116`, `U:backend/internal/service/mistral_acp_egress.go:110`.
This path applies when caller tools keep code mode available.
Without caller tools, egress removes `tools` and `tool_choice`.

This confirms a source-level mismatch between tool visibility and execution permission.
It does not establish that every observed failed turn selected a native tool.
The trace confirms the filesystem tools above. It does not establish exposure of every requested example, such as `todo` or `web_search`.

#### Search remains available despite the catalog instruction

The catalog tells the model `NEVER call search_tool_functions`.
It lists each complete caller schema and directs calls through `run_typescript`.
See `P3:520`, `U:backend/internal/service/mistral_acp_mcp.go:191`.

Egress keeps both `run_typescript` and `search_tool_functions`.
See `P3:138`, `U:backend/internal/service/mistral_acp_egress.go:132`.
The permission callback also accepts both exact names.
See `P3:2444`, `U:backend/internal/service/mistral_acp_runtime.go:1700`.
Thus search is discouraged by text, not blocked by this plugin.

Vibe also adds stock Core guidance despite the custom agent prompt.
The app server sets `RustPromptSettings(guidance="stock")`.
See `V:vibe/app_server/_runtime.py:2299` and `:2328`.
Core adds generic and programmatic guidance before the custom use-case instructions.
See `V:harness/core/src/core/prompt/system.rs:73` and `:89`.
The stock tool text tells the model to discover unfamiliar function signatures.
See `V:harness/core/src/core/prompt/default_prompts.json:29` and `:31`.

These instructions conflict with the plugin's instruction to avoid discovery.
Search can complete internally and trigger another model round.
Its presence does not by itself cause `tool_denied` or a transport failure.
Core handles discovery directly at `V:harness/core/src/core/tools/execution/batch.rs:114`.

#### Other denial and tool-error boundaries

| Boundary | Exact behavior | Source |
| --- | --- | --- |
| Plugin ACP permission callback | Requires the active matching session and an `allow_once` option. Allows code-mode names or a declared session MCP name. Other requests return outcome `cancelled`. | `P3:2428`, `U:backend/internal/service/mistral_acp_runtime.go:1684` |
| Unsupported ACP callback | Returns JSON-RPC `-32601`, `Client capability is unavailable`. | `P3:2429`, `U:backend/internal/service/mistral_acp_runtime.go:1685` |
| Vibe approval callback | A cancelled outcome leaves the decision as DENY. | `V:vibe/acp/agent.py:1066`, `:1102` |
| Runtime deny policy or rejected approval | Returns `tool_denied`. An absent approval callback returns `approval_required`. | `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_local_actions.py:1800` |
| Permission resolver denial | Returns `tool_denied` before classification. | Same file, `:1872` |
| Disabled process authority or process policy | Returns `tool_denied` or `approval_required`. Background-process schemas are disabled by this plugin. | `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_runtime.py:4488`. `V:vibe/app_server/_runtime.py:2367`. `P3:1183`, `U:backend/internal/service/mistral_acp_runtime.go:439` |
| Invalid MCP body or body over 4 MiB | Returns local HTTP 400. It does not directly set step failure. | `P3:661`, `U:backend/internal/service/mistral_acp_mcp.go:332` |
| Unknown MCP tool or non-object arguments | Returns JSON-RPC `-32602`. Null or absent arguments first become `{}`. | `P3:691`, `U:backend/internal/service/mistral_acp_mcp.go:362` |
| Closed MCP batch | Returns a JSON-RPC error. A waiting call can receive `-32000`. | `P3:677`, `P3:729`, `U:backend/internal/service/mistral_acp_mcp.go:348`, `:400` |
| Second call with `parallel_tool_calls=false` | Returns an MCP error result instead of a caller tool call. | `P3:717`, `U:backend/internal/service/mistral_acp_mcp.go:388` |
| Invalid model tool arguments | Core creates a failed tool result, then the turn can continue. | `V:harness/core/src/core/tools/execution/batch.rs:104` |
| `run_typescript` syntax error | The code engine returns a `SyntaxError` result. | `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:460` |
| Uncaught program or nested tool failure | Core creates `ToolResult::Failure`. A nested `ToolError` preserves its code, including `tool_denied`. | `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:469`, `:510`, `:542` |

Routine tool failure differs from immediate turn transport failure.
Core can return the failed result to the model and request another completion.
These extra rounds can then reach the plugin's physical attempt limit.

The permission callback uses a title, a saved tool title, or a tool ID.
It does not use `_meta.tool_name` to identify the tool.
See `P3:2442`, `U:backend/internal/service/mistral_acp_runtime.go:1698`.
A title mismatch can cause denial, but the inspected generic MCP title normally matches the accepted prefix.
See `V:vibe/acp/session_updates.py:376` and `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_projection.py:2294`.

MCP configuration names also match the allowlist.
Vibe names them `<server>_<remote_tool>`, and groups them as `mcp_<server>`.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_mcp_naming.py:97` and `:153`.
The plugin creates the session alias and catalog prefix at `P3:509`, `U:backend/internal/service/mistral_acp_mcp.go:180`.
No unconditional MCP naming failure emerged from this trace.

#### The physical attempt limit can end a partial stream

`admitAttempt` permits three upstream calls per step, or six when session MCP tools exist.
The next admission sets `Mistral ACP exceeded upstream attempt limit` and cancels upstream work.
See `P3:2374`, `U:backend/internal/service/mistral_acp_runtime.go:1630`.
Egress returns local HTTP 403 for that rejected admission.
See `P3:182`, `U:backend/internal/service/mistral_acp_egress.go:176`.

This counter covers internal model rounds and retries.
It does not count only caller-visible tool calls.
It resets for each new step, including a resumed caller step.
See step creation at `P3:1783`, `U:backend/internal/service/mistral_acp_runtime.go:1039`.

The following chain fits the observed symptoms:

```text
caller Chat request with tools
  -> internal completion emits thought/text
  -> discovery, native-tool denial, or code error
  -> failed internal result enters Vibe history
  -> another completion emits thought/text under the same UUID
  -> seventh physical attempt exceeds the six-attempt limit
  -> ACP pipe fails before a caller MCP call and terminal chunk
  -> raw Chat writer sends the generic interruption SSE error
```

The chain is a source-supported hypothesis, not an observed remote execution trace.
An interruption with fewer than six attempts can instead come from egress, worker, RPC, or idle failure.

### 3. Failure paths after partial ACP output

All applicable turn failures converge on the pipe and shared Chat error path above.
Before first output, ACP can instead return a local HTTP response or a failover error.
See `P4:1003`, `U:backend/internal/service/mistral_acp.go:970`.

| Trigger | Active-turn effect and distinction | Exact source |
| --- | --- | --- |
| Egress connection failure or transport timeout | Stores a redacted text failure. Cancels the active upstream step. A round-two failure can follow visible round-one output. | `P3:242`, `P3:2400`, `U:backend/internal/service/mistral_acp_egress.go:236`, `U:backend/internal/service/mistral_acp_runtime.go:1656` |
| Egress HTTP 4xx, 5xx, or blocked redirect | Stores classified status and provider message. Returns local HTTP 400 to Vibe and fails the step. | `P3:253`, `U:backend/internal/service/mistral_acp_egress.go:247`. Step cancellation at `P3:2413`, `U:backend/internal/service/mistral_acp_runtime.go:1669` |
| Egress EOF before `[DONE]` | Stores `errACPUpstreamTruncated`. Earlier finish or usage alone does not satisfy this egress reader. | `P3:277`, `P3:314`, `U:backend/internal/service/mistral_acp_egress.go:271`, `:308` |
| Egress read error or Vibe closes its egress request | Stores the safe read error or `errACPEgressAborted`. The deferred path can replace it with the step context error. | `P3:189`, `P3:318`, `U:backend/internal/service/mistral_acp_egress.go:183`, `:312` |
| Egress body over 32 MiB, invalid JSON, or invalid URL | Stores step failure and rejects the local request. Can occur on a later internal round. | `P3:166`, `U:backend/internal/service/mistral_acp_egress.go:160` |
| Upstream SSE line over 16 MiB | Sets a step failure and ends egress. | `P3:290`, `U:backend/internal/service/mistral_acp_egress.go:284` |
| Physical attempt count exceeds 3 or 6 | Stores the explicit attempt-limit failure and cancels upstream. | `P3:2380`, `U:backend/internal/service/mistral_acp_runtime.go:1636` |
| Worker exit, stdout EOF, invalid RPC JSON, invalid RPC ID, or oversized stdout line | Fails pending RPCs. Most cases become `vibe-acp worker stopped`. Invalid parsed session updates can retain a specific error. | `P3:1540`, `U:backend/internal/service/mistral_acp_runtime.go:796`. Pending failure at `P3:1308`, source `:564` |
| Worker outbound queue fills | The queue has 1024 slots. `sendAsync` cancels the worker when its nonblocking send fails. | `P3:1105`, `P3:1450`, `U:backend/internal/service/mistral_acp_runtime.go:361`, `:706` |
| Queued update bytes exceed 8 MiB | Clears queued updates, stores overflow, and cancels output and upstream contexts. | `P3:1676`, `U:backend/internal/service/mistral_acp_runtime.go:932` |
| Required-tool withheld output exceeds 8 MiB | Returns an emit error. A cold required-tool step has not yet released that text, so this usually precedes caller output. | `P4:864`, `U:backend/internal/service/mistral_acp.go:831` |
| `session/prompt` RPC error or invalid final result JSON | Returns the RPC error or JSON error after prior updates. | `P3:1856`, `U:backend/internal/service/mistral_acp_runtime.go:1112` |
| Manager shutdown, lost step ownership, or recovered turn panic | Returns an internal error. Caller-context cancellation remains a separate cause. | `P3:1792`, `P3:1814`, `P3:1726`, `U:backend/internal/service/mistral_acp_runtime.go:1048`, `:1070`, `:982` |
| Physical drain exceeds two seconds | Forces worker closure and joins a drain-timeout error into the turn error. | `P3:2239`, `U:backend/internal/service/mistral_acp_runtime.go:1495` |
| Raw Chat idle timeout | Closes the body. Without a terminal signal, returns a typed generic stream error. | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:445`, `:499` |
| Downstream write error or caller context cancellation | Marks client abort. The raw Chat truncation branch excludes this case. Error-frame delivery is unavailable on a failed connection. | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:371`, `:490` |

The MCP 4 MiB limit is a local tool-request error, not a direct step-failure assignment.
It can cause a failed tool result or a later ACP runtime error.
Do not equate that limit with an immediate interruption in every case.

An unexpected successful `stopReason` does not itself cause a stream failure.
The adapter maps tool calls, length, and refusal specially. Other successful reasons become `stop`.
See `P4:767`, `U:backend/internal/service/mistral_acp.go:734`.
Vibe's repeated-tool-failure and iteration limits can finish a turn successfully before the plugin attempt limit.
See `V:harness/core/src/core/turn.rs:867`.

On error, ACP skips the normal final chunk, usage, and `[DONE]` path.
See `P4:921`, `P4:948`, and `U:backend/internal/service/mistral_acp.go:888`, `:915`.
This explains zero client-recorded usage despite generated output and possible measured upstream usage.
It does not establish zero server billing.

Worker diagnostics can lose the useful cause.
The reader does not inspect `scanner.Err()` after its loop.
Process wait errors are discarded, while stderr alone does not fail the turn.
See `P3:1540`, `P3:1269`, and `U:backend/internal/service/mistral_acp_runtime.go:796`, `:525`.
`acpRPCError.Error()` retains only the code, not Message or Data.
See `P3:897`, `U:backend/internal/service/mistral_acp_runtime.go:153`.
The client cannot recover those details from the generic interruption message.

### 4. Direct HTTP and duplicate ThinkChunk input

#### Current code keeps one leading thinking block

The current direct HTTP path handles assistant history as follows:

| Incoming assistant content | Outgoing content | Source |
| --- | --- | --- |
| One usable thinking block plus scalar `reasoning_content` | Keeps the existing block. Does not add scalar reasoning again. Moves the block first when needed. | `P4:1556`, `U:backend/internal/service/mistral_http.go:368` |
| Two or more usable thinking blocks | Merges them into one leading block. | `P4:1567`, `U:backend/internal/service/mistral_http.go:379` |
| No usable thinking block plus scalar reasoning | Creates one leading block from the scalar. | `P4:1575`, `U:backend/internal/service/mistral_http.go:387` |
| Non-array text plus scalar reasoning | Creates one thinking block, then the text block. | `P4:1526`, `U:backend/internal/service/mistral_http.go:338` |
| Model metadata disables reasoning | Removes thinking blocks and does not add scalar reasoning. | `P4:1549`, `U:backend/internal/service/mistral_http.go:361` |

The normalizer prefers `reasoning_content` over scalar `reasoning` when it needs a fallback.
See `P4:1517`, `U:backend/internal/service/mistral_http.go:329`.
It then constructs a new assistant wire message with normalized `Content` and `ToolCalls`.
It does not copy the separate scalar reasoning fields into that wire message.
See `P4:1780`, `U:backend/internal/service/mistral_http.go:592`.

Therefore this valid incoming shape does not become two leading blocks in current code:

```json
{
  "role": "assistant",
  "content": [
    {"type": "thinking", "thinking": [{"type": "text", "text": "plan"}]},
    {"type": "text", "text": "answer"}
  ],
  "reasoning_content": "plan"
}
```

The outgoing assistant content retains one thinking block and one text block.
This is a branch trace, not an executed regression test.
ACP cold history also omits prior thinking blocks instead of using this direct HTTP serialization.
See `P4:568`, `U:backend/internal/service/mistral_acp.go:535`.

The seven saved HTTP 400 request bodies show what OMP sent to its endpoint.
They do not show the post-normalization provider wire request.
See `omp-mistral-custom-logs-and-sessions.md:348` and `:368`.
The historical failure remains real, but the proposed current double-add mechanism is refuted by the inspected branch.

#### Effort, tools, IDs, and response handling

| Item | Current behavior | Source |
| --- | --- | --- |
| Model name | Lowercases and removes a leading `mistral/`. | `P4:1332`, `U:backend/internal/service/mistral_http.go:144` |
| `reasoning_effort` | Unknown model metadata passes a nonempty effort unchanged. Known metadata can remove or coerce it. | `P4:84`, `P4:1849`, `U:backend/internal/service/mistral_acp.go:51`, `U:backend/internal/service/mistral_http.go:661` |
| Thinking allowance | Unknown metadata permits thinking. Known `Reasoning=false` disables it. | `P4:1640`, `U:backend/internal/service/mistral_http.go:452` |
| Token limit | Prefers positive `max_completion_tokens`. Writes `max_tokens` and removes the former field. | `P4:1336`, `P4:1842`, `U:backend/internal/service/mistral_http.go:148`, `:654` |
| Tool definitions | Normalizes function tools. Removes legacy `functions` and `function_call`. | `P4:1221`, `P4:1621`, `U:backend/internal/service/mistral_http.go:33`, `:433` |
| Tool IDs | Maps history IDs to unique nine-character IDs. Restores mapped IDs in responses. New response IDs pass through. | `P4:1668`, `P4:2187`, `U:backend/internal/service/mistral_http.go:480`, `:999` |
| Tool history | Synthesizes missing call IDs and cancelled results. Skips orphan or duplicate result messages. | `P4:1708`, `P4:1763`, `P4:1798`, `U:backend/internal/service/mistral_http.go:520`, `:575`, `:610` |
| Stream thinking output | Converts Mistral thinking arrays into `reasoning_content` and text into `content`. | `P4:2202`, `U:backend/internal/service/mistral_http.go:1014` |
| Finish after tool output | Changes `stop` to `tool_calls`. Preserves other finish reasons. | `P4:2240`, `U:backend/internal/service/mistral_http.go:1052` |
| Valid SSE error payload without choices | Preserves it unchanged. It does not invent a terminal chunk. | `P4:2113`, `P4:2151`, `U:backend/internal/service/mistral_http.go:925`, `:963` |
| Invalid response JSON | Returns `invalid Mistral response JSON` as a read error. | `P4:2148`, `U:backend/internal/service/mistral_http.go:960` |
| EOF or source read error | Preserves the terminal reader error. Does not synthesize finish or `[DONE]`. | `P4:2091`, `P4:2108`, `U:backend/internal/service/mistral_http.go:903`, `:920` |

Direct HTTP response normalization applies to successful `vibe_http` and `payg` responses.
See `P4:1983`, `U:backend/internal/service/mistral_http.go:795`.
After partial direct output, a non-EOF read error can produce the same generic interruption SSE frame.
A clean EOF without any raw terminal signal produces the distinct truncation message.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:499`.

A valid provider error SSE can reach the client before that shared truncation check.
An error object alone is not a raw terminal signal.
Its exact client result depends on which frame the client handles first.
See `U:backend/internal/service/openai_raw_stream_truncation.go:42`.

### 5. Version history does not identify the remote deployment

The read-only review inspected the last 20 parent commits and all six retained plugin commits.
Times below use UTC+08:00.

| Commit | Time | Relevant change |
| --- | --- | --- |
| Plugin `735ab72` | 2026-12-13 19:13:02 | Standalone build kit. |
| Plugin `89c036a` | 2026-12-13 19:16:14 | First full provider, ACP runtime, and quota UI. |
| Plugin `0a3e037` | 2026-12-16 18:59:31 | Build cache changes. |
| Plugin `2b5c026` | 2026-12-17 00:05:23 | Runtime download UI and account submit gate. |
| Plugin `9c9c9d4` | 2026-12-21 15:09:15 | Major runtime and gateway changes, quota monitor, and v0.2.30 adaptation. |
| Plugin `63031fa` | 2026-12-24 01:26:50 | Model filtering and migration 900. P3 and P4 do not change. |
| Parent `b50d0ba` | 2026-12-24 01:29:18 | Advances plugin from `9c9c9d4` to `63031fa`. Changes default Sub2API tag to v0.2.32. |

Sources are `git log -n 20 --format='%h %ai %s'` in the parent and plugin repositories.
Commit scope comes from `git show --stat` and the parent `b50d0ba` diff.

The earliest full plugin commit already contains the one-block and merge-many thinking branches.
See `89c036a:patches/0004-gateway-forwarding.patch:1406`, `:1417`, and `:1425`.
It also contains the same three/six-attempt policy.
See `89c036a:patches/0003-runtime-session.patch:2819`.

The December 6–7 duplicate-ThinkChunk records predate that December 13 commit.
This history cannot identify which earlier server or adapter generated them.
Current build defaults and ignored local v0.2.29 artifacts do not establish the remote server version.

### 6. Acceptance evidence and next correlation step

No build, test suite, real Vibe process, or model call ran during this follow-up.
The applied-source and Vibe-source traces establish the code mechanisms above.
They do not reproduce the remote incident.

The plugin runtime tests use a fake Go agent rather than the actual Vibe code-mode engine.
Their MCP fixture calls the local MCP endpoint directly.
See `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go:45` and `:289`.
Those fixtures cannot establish whether the real model sees denied native filesystem tools.
The prior report inventories test coverage at `mistral-plugin-code-audit.md:585`.

The preferred next step is remote event correlation for one known interrupted timestamp.
The coordinator must get the effective server version, plugin revision, Vibe version, account ID, and selected lane.
Then compare these existing records:

| Record | What it resolves | Source |
| --- | --- | --- |
| `Mistral lane selected` | ACP versus direct HTTP. Debug level. | `P4:1920`, `U:backend/internal/service/mistral_http.go:732` |
| `Mistral ACP turn failed` | Attempt count, duration, safe failure text, stop reason, and physical upstream request ID. | `P4:919`, `U:backend/internal/service/mistral_acp.go:886` |
| `Mistral ACP egress rejected` | Later-round HTTP status and provider request ID. | `P3:261`, `U:backend/internal/service/mistral_acp_egress.go:255` |
| `Mistral ACP egress transport failed` | Physical connection failure. | `P3:248`, `U:backend/internal/service/mistral_acp_egress.go:242` |
| `openai chat_completions raw: stream read error` | Pipe or transport cause before client sanitization. | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:482` |
| `openai chat_completions raw: data interval timeout` | Effective idle timeout caused termination. | Same file, `:452` |
| `openai chat_completions raw: upstream stream truncated before terminal chunk` | Stream boundary and underlying cause. | Same file, `:504` |
| `Mistral ACP worker exited unexpectedly` | Worker failure near the turn. Existing log lacks exit status and stable worker ID. | `P3:1285`, `U:backend/internal/service/mistral_acp_runtime.go:541` |

An explicit attempt-limit error with six admitted attempts would confirm the attempt-cap branch for a tool-bearing step.
A later-round HTTP error, worker stop, or idle record would select a different branch.
Native-tool event evidence is needed to connect a confirmed cap failure specifically to `tool_denied`.
Session logging is disabled in the generated runtime config, so ordinary deployment logs may lack those internal events.

For a later repair, align Core's visible tool catalog with the execution allowlist.
Preserve the native-tool denial boundary.
Also make the caller catalog and stock discovery guidance consistent.
The coordinator should select any attempt-policy change from the actual failed-step evidence.

### Related specifications

| Spec | Applicable contract |
| --- | --- |
| `.trellis/spec/plugins/mistral-provider.md:1` | Mistral mode isolation, runtime lifecycle, and test ownership. |
| `.trellis/spec/plugins/persistence-and-runtime.md:1` | Error causes, non-200 evidence, stream termination, and shutdown admission. |
| `.trellis/spec/plugins/delivery-and-patches.md:1` | Applied-source inspection and established build/test entry points. |
| `.trellis/spec/engineering/errors-and-logging.md:1` | Safe context, preserved causes, and one logging owner. |
| `.trellis/spec/guides/tool-use.md:1` | Inspect applied patches and use file tools for edits. |

## Caveats / Not Found

- The remote version, selected account lane, and matching server event remain unknown.
- The older ThinkChunk failures have no matching retained historical server source or provider-wire payload.
- The Vibe findings describe the pinned release source. The remote binary identity remains unverified.
- The temporary checkout directory moved to system Trash. The original `/tmp/mistral-deep-dive.KfySKc` path no longer exists.
