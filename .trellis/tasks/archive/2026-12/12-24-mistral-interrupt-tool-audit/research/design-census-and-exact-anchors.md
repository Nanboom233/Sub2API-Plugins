# Research: Stage 1 design census and exact code anchors

- Query: Verify the six design details in `task-design-census.md` before design and implementation planning.
- Scope: Mixed. Current plugin patches, all flat plugin test suites, applied Sub2API source, and pinned Vibe source.
- Date: 2026-12-24, Asia/Shanghai.
- Task: `.trellis/tasks/12-24-mistral-interrupt-tool-audit`.

## Findings

### Source identity and citation rules

The applied source uses Sub2API `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6`.
All six current Mistral patches applied in order with `git apply --binary`.
The source archive has no Git metadata.

| Key | Source |
| --- | --- |
| P1 | `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` |
| P2 | `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` |
| P3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` |
| P4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` |
| P5 | `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` |
| P6 | `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` |
| U | Applied source. Paths start at the Sub2API root. |
| V | Vibe `v3.2.0`, commit `4f1f29beb9586757b1015728913f842bfb1f9def`. |
| T:runtime | `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` |
| T:service | `plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go` |
| T:handler | `plugins/sub2api-mistral-provider/tests/test_mistral_handler_test.go` |
| T:repo | `plugins/sub2api-mistral-provider/tests/test_account_repo_mistral_quota_test.go` |
| T:UI | `plugins/sub2api-mistral-provider/tests/test_mistral_account_ui.test.ts` |
| T:build | `plugins/sub2api-mistral-provider/tests/test_build.py` |
| T:installer | `plugins/sub2api-mistral-provider/tests/test_installer_test.go` |

In each symbol table, `U:<line>` refers to the full applied file named above that table.
These are file lines, not hunk offsets.
Every mapped line in the five new service files was checked against its patch text.
All five files matched.
Existing upstream files can have application offsets. Their citations below use the actual applied lines.
Unchanged upstream helpers have no P1–P6 line. Their plugin call sites supply the patch anchor.

Primary external references:

- [Sub2API base source](https://github.com/Wei-Shaw/sub2api/tree/998890b2d8841464191cea06a297b27d39adb2f6).
- [Vibe source](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).
- [Vibe ACP update serialization](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/session_updates.py).
- [Vibe ACP event forwarding](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/acp/agent.py).
- [Vibe app-server event consumer](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/vibe/app_server/session.py).
- [Vibe Mistral message serializer](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py).
- [Vibe native tool result serialization](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/tools/result.rs).
- [Vibe program result and failure serialization](https://github.com/mistralai/mistral-vibe/blob/4f1f29beb9586757b1015728913f842bfb1f9def/harness/core/src/core/features/programmatic_tool_calling/execution.rs).

### 1. Keepalive comments are valid, but conversion drops them

`sendMistralCCUpstreamRequest` is the only direct caller of `forwardViaMistralACP`.
See `P4:1928`, `U:backend/internal/service/mistral_http.go:740`.
`sendCCUpstreamRequest` routes Mistral calls there at `P4:2433`, `U:backend/internal/service/openai_gateway_cc_pipeline.go:242`.

| Consumer | Exact path and behavior | Idle timer behavior |
| --- | --- | --- |
| Raw Chat | `U:backend/internal/service/openai_gateway_chat_completions_raw.go:233` sends the request. Line `288` calls `streamRawChatCompletions`. Its `handleLine` at `392` passes every line to `writeLine` at `414`. A comment and its blank separator pass through unchanged after output release. The plugin entry is `P4:2433`. | `350` uses `anthropicNativeStreamInterval`. The pump at `426` delivers each comment line and blank line. Both reset its timer. |
| HTTP Responses through Chat | `U:backend/internal/service/openai_gateway_responses_chat_fallback.go:159` sends through the shared pipeline. Line `275` calls `scanCCStream`. At `U:backend/internal/service/openai_gateway_cc_pipeline.go:342`, the extractor rejects the comment. No converted event results. Plugin entry: `P4:2433`. | The pump at `393` resets before `handleLine` rejects the line. Blank lines also reset it. |
| Anthropic Messages through Chat | `P4:2493`, `U:backend/internal/service/openai_gateway_messages.go:38` attach Mistral state. Protocol selection at `78` routes Chat to `forwardAnthropicViaRawChatCompletions` at `86`. `U:backend/internal/service/openai_gateway_messages_chat_fallback.go:145` sends. Line `250` uses the same `scanCCStream`. Comments produce no Anthropic event. | The same line pump resets on comments and blank lines. The other Responses-native loops in `openai_gateway_messages.go` do not read this ACP Chat response. |
| Mistral WebSocket HTTP bridge | `P4:2587`, `U:backend/internal/service/openai_ws_http_bridge.go:623` call the bridge. `P4:2305`, `U:backend/internal/service/mistral_http.go:1117` wrap the ACP body. `mistralChatResponsesBody.Read` at `1146` reads comments internally. The parser drops them. | The body wrapper has no idle timer. The outer bridge uses a plain scanner at `U:backend/internal/service/openai_ws_http_bridge.go:783`, `821`. It receives no bytes for comment-only input. No line-pump timer exists in this loop. |

The common extractor accepts only `data:` at `U:backend/internal/service/openai_gateway_response_handling.go:1136`.
The frame parser explicitly drops `:` lines at `1178`.
Its blank-line dispatch returns no frame without data at `1195`.
Thus a standalone `: keepalive\n\n` cannot become invalid JSON or a false completion event.
The bridge reader and handler anchors are `P4:2334` / `U:backend/internal/service/mistral_http.go:1146` and `P4:2358` / `U:backend/internal/service/mistral_http.go:1170`.

The pump resets on delivery, before the caller inspects content.
See `U:backend/internal/service/openai_gateway_anthropic_native_pump.go:119`, `126`, `141`, and `151`.
Its timeout branch prefers an already queued line at `106`.
An interval of zero disables this timer at `170`.

Three edge conditions affect the design:

1. Raw Chat can buffer comments before output release. Its refusal detector requires semantic content, reasoning, calls, usage, or an error.
   See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:364` and `U:backend/internal/service/openai_silent_refusal.go:44`, `110`.
   A comment cannot release that buffer. After the first real ACP output, comments pass and flush normally.
2. Responses, Messages, and WebSocket clients do not receive these comments. The comments protect internal Chat reading, not downstream network inactivity limits.
   A downstream proxy can still close a silent converted stream. Do not claim universal client-visible heartbeats.
3. A synthetic comment resets downstream idle timers. Therefore it must never refresh ACP's own real-activity clock.
   Otherwise a dead worker or stalled upstream body can stay alive indefinitely.

Serialize each complete comment with complete data frames through one writer owner.
Concurrent unsynchronized writes can put a comment inside JSON or split an SSE frame.
Start comments only after real streaming output starts. Do not make a comment satisfy `ready`, first-token timing, or required-tool output release.
Stop the ticker before terminal output and on every failure or body close.

The account connection test is another reader outside the four gateway consumers.
`P4:1168`, `U:backend/internal/service/mistral_acp.go:1135` sends through the same lane.
Line `1148` calls `processOpenAIChatCompletionsStream`.
That reader drops non-data lines at `U:backend/internal/service/account_test_service.go:3017` and stops at `[DONE]` at `3023`.
It has no separate line idle timer.

### 2. Reuse the existing interval helper and generic header timeout

All values below are integer seconds in `GatewayConfig`.
The fields are upstream code. The manager construction boundary is `P4:231`, `U:backend/internal/service/mistral_acp.go:198`.

| Field | Type and default | Exact upstream anchors | Effective use |
| --- | --- | --- | --- |
| `Gateway.StreamDataIntervalTimeout` | `int`, `180` | `U:backend/internal/config/config.go:1187`, default `2715`, validation `3632` | `0` disables idle detection. Other accepted values are `30`–`300`. Reuse for ACP inactivity and setup bounds. |
| `Gateway.StreamKeepaliveInterval` | `int`, `10` | Same file `1192`, default `2717`, validation `3646` | `0` disables keepalives. Other accepted values are `5`–`30`. Reuse this cadence. |
| `Gateway.ResponseHeaderTimeout` | `int`, `600` | Same file `1077`, default `2584`, validation `3562` | Generic upstream header timeout. `0` disables it. Mistral uses this profile. |
| `Gateway.OpenAIResponseHeaderTimeout` | `int`, `0` | Same file `1080`, default `2585`, validation `3565` | Applies only to the OpenAI transport profile. It is not the effective ACP egress header timeout. |
| `Gateway.GrokResponseHeaderTimeout` | `int`, `120` | Same file `1084`, default `2587`, validation `3568` | Grok profile only. Keep unchanged. |
| `Gateway.ImageStreamDataIntervalTimeout` | `int`, `900` | Same file `1194`, default `2718` | Image paths only. Keep unchanged. |
| `Gateway.NonStreamClientDisconnectTimeout` | `int`, `1800` | Same file `1190`, default `2716` | Anthropic disconnect-drain policy. It is not an ACP non-stream operation timeout. |

`anthropicNativeStreamInterval(cfg *config.Config) time.Duration` already implements the nil and zero rules.
See `U:backend/internal/service/openai_gateway_anthropic_native_pump.go:170`.
Raw Chat and `scanCCStream` already use it at `openai_gateway_chat_completions_raw.go:350` and `openai_gateway_cc_pipeline.go:384`.
No `streamDataIntervalTimeout()` method exists in the inspected service source.
Do not add a duplicate getter with different zero defaults.

Mistral explicitly selects `HTTPUpstreamProfileDefault`.
See `P1:317`, `U:backend/internal/service/mistral.go:43`.
ACP sets it before `m.upstream.Do` at `P3:204`, `U:backend/internal/service/mistral_acp_egress.go:198`.
Direct HTTP does the same at `P4:2011`, `U:backend/internal/service/mistral_http.go:823`.
Generic transport settings read `Gateway.ResponseHeaderTimeout` at `U:backend/internal/repository/http_upstream.go:1333`, `1348`.
The nil-config transport fallback is `300s` at `58`. A normally loaded config supplies `600s`.
The OpenAI override at `982` does not apply to Mistral's default profile.
HTTP header timeouts do not limit body reads.

Current manager plumbing:

- `OpenAIGatewayService.cfg` is `*config.Config` at `U:backend/internal/service/openai_gateway_service.go:475`.
- `httpUpstream` is `HTTPUpstream` at `483`.
- `mistral mistralRuntime` is the sole plugin composition field at `P4:2507`, `U:backend/internal/service/openai_gateway_service.go:468`.
- `mistralACPRuntime` passes root, memory limit, and upstream only at `P4:231`, `U:backend/internal/service/mistral_acp.go:198`.
- `newMistralACPManager` has no config or duration argument at `P3:1036`, `U:backend/internal/service/mistral_acp_runtime.go:292`.
- The manager has no timeout fields at `P3:865`, `U:backend/internal/service/mistral_acp_runtime.go:121`.

Pass the resolved stream interval and keepalive cadence through this existing constructor boundary.
Store durations on the manager. Keep the header timeout in the shared HTTP transport.
No new service field, global config key, `HTTPUpstream` method, or repository change is necessary for that plumbing.

| Existing ACP timeout or limit | Value | Dual anchors | Current boundary |
| --- | --- | --- | --- |
| `acpAcquireTimeout` | `15s` | `P3:776`, `U:backend/internal/service/mistral_acp_runtime.go:32` | Pool wait timer at `P3:1881` / `U:1137`. It does not bound all worker-start or cleanup work. |
| `acpDrainTimeout` | `2s` | `P3:777`, `U:backend/internal/service/mistral_acp_runtime.go:33` | Physical attempt drain at `P3:2239` / `U:1495`. |
| `acpParkTTL` | `30s` | `P3:778`, `U:backend/internal/service/mistral_acp_runtime.go:34` | Parked session lifetime at `P3:2263` / `U:1519`. |
| Install context | `10min` | `P3:1037`, `U:backend/internal/service/mistral_acp_runtime.go:293` | Runtime provisioning. |
| Worker initialization | `90s` | `P3:1148`, `U:backend/internal/service/mistral_acp_runtime.go:404` | `initialize` RPC. |
| Loopback HTTP server | header `10s`, connection idle `30s` | `P3:1082`, `U:backend/internal/service/mistral_acp_runtime.go:338` | Request headers and idle connections. Not an active SSE read timeout. |
| Worker graceful close | `2s` before cancellation | `P3:1337`, `U:backend/internal/service/mistral_acp_runtime.go:593` | Process close. |
| Session cleanup | `10s` | `P3:2202`, `U:backend/internal/service/mistral_acp_runtime.go:1458` | Wait for prompt, `session/close`, `_session/delete`. |
| ACP response body close | `10s` | `P4:758`, `U:backend/internal/service/mistral_acp.go:725` | Wait for `produce` termination. |
| Gateway runtime shutdown | `10s` | `P4:272`, `U:backend/internal/service/mistral_acp.go:239` | Runtime manager and install stop. |
| `acpMaxFrameBytes` | `16 MiB` | `P3:775`, `U:backend/internal/service/mistral_acp_runtime.go:31` | RPC frame and egress line limit. |
| `acpMaxPendingUpdateKB` | `8 MiB`, despite its name | `P3:779`, `U:backend/internal/service/mistral_acp_runtime.go:35` | Queued ACP updates and withheld output. |

Cold setup currently has cancellation but no duration limit.
`startColdStep` uses `context.WithCancel(ctx)` at `P3:2027`, `U:backend/internal/service/mistral_acp_runtime.go:1283`.
It calls `session/new` at `P3:2077` / `U:1333`.
It then calls `session/set_config_option` for `agent` at `P3:2081` / `U:1337`.
It optionally sets `max_tokens` at `P3:2085` / `U:1341`.
It sends `session/prompt` at `P3:2123` / `U:1379`.
`rpc.call` waits only for the result or its context at `P3:1519` / `U:775`.

Use one configured setup budget across `session/new` and config RPCs.
Use an activity clock for active-turn idle detection. Update it on actual upstream bytes and accepted current-session notifications.
The egress read is `P3:285`, `U:backend/internal/service/mistral_acp_egress.go:279`.
The notification boundary is `P3:1660`, `U:backend/internal/service/mistral_acp_runtime.go:916`.
Count metadata-only valid notifications before the text-empty return at `P3:1669` / `U:925`.
Reject stale-session notifications before they update liveness.

Also bound each admitted upstream body's read inactivity with the same configured interval.
Only that body's real bytes refresh its read timer. ACP notifications must not mask a stalled physical body.
Start the body-read timer after response headers. Keep the shared header timer on `Do`.
Cancel and close the body on read timeout so the blocked reader and physical-attempt drain can finish.

For positive idle and keepalive values, use `min(configuredCadence, idleInterval/2)` as the effective cadence.
This avoids the valid `30s` idle and `30s` keepalive configuration racing at its first tick.
Keep a configured zero cadence disabled. When idle detection is disabled, use the configured positive cadence without this cap.

The activity guard must cover pre-first-output waiting, required-tool withholding, and non-stream `produce`.
Those paths precede any downstream scanner timeout.
See `P4:864` / `U:backend/internal/service/mistral_acp.go:831`, `P4:970` / `U:937`, and `P4:988` / `U:955`.
An absolute whole-turn deadline would incorrectly stop long turns with continuous real activity.
When the configured idle interval is zero, disable the new idle and setup bounds without calling `WithTimeout` with zero.
Retain the independent provisioning, acquire, cleanup, and process limits above.

### 3. The resume key includes tool choice through the config hash

`resumeMatches` checks account ID, config hash, history prefix, batch length, and each call's ID, name, and canonical arguments.
See `P3:1387`, `U:backend/internal/service/mistral_acp_runtime.go:643`.
It does not compare a separate `requireTool` or `forcedTool` field.
However, `mistralACPConfigHash` includes `turn.toolChoice` and `turn.parallelToolCalls`.
It also includes the filtered tool schemas and system text.
See `P4:650`, `U:backend/internal/service/mistral_acp.go:617`.

| Turn 1 to Turn 2 | Actual result |
| --- | --- |
| `auto` to `required` | Different `toolChoice` changes the config hash. The old parked session does not match. Turn 2 starts cold. |
| `auto` to a forced tool | Both `toolChoice` and usually the filtered tool list change. Turn 2 starts cold. |
| `required` to `required` | The config can match. The current resumed-event bypass affects this request. |
| Same forced tool to same forced tool | The config can match. The bypass also affects this request. |
| `auto` to `auto` | The config can match. Automatic output must remain immediate. |

The builder sets `required` at `P4:427` / `U:backend/internal/service/mistral_acp.go:394`.
It sets `tool:<name>` at `P4:431` / `U:398`.
For a forced choice, it exposes only that declared tool at `P4:418` / `U:385`.
The manager resumes without sending a new prompt at `P3:1797`, `U:backend/internal/service/mistral_acp_runtime.go:1053`.
It releases the old MCP replies, then emits `resumed` at `P3:1801` / `U:1057`.

`produce` initializes `requireTool := turn.toolChoice != ""` and `toolSeen == false` for each request.
See `P4:815`, `U:backend/internal/service/mistral_acp.go:782` and `P4:830` / `U:797`.
The `resumed` branch then sets `toolSeen = true` at `P4:861` / `U:828`.
Its comment explicitly treats the previous step as satisfying the current request's requirement.
This is the defect. The earlier tool call belongs to the previous HTTP request.

The clean correction is to keep `resumed` as a no-output event and remove its `toolSeen` assignment.
Keep `toolSeen` false until this request emits `tools` at `P4:881` / `U:848`.
Keep the existing withholding test at `P4:864` / `U:831`.
Keep the existing end check at `P4:910` / `U:877`.
If the resumed request ends without a new tool, return `errMistralRequiredToolMissing`.
Do not flush its withheld text or emit `[DONE]`.
Automatic mode has `requireTool == false`, so this correction does not delay its text or reasoning.

The stream buffer stores text and reasoning until a new tool arrives.
Its limit is `8 MiB` at `P4:865` / `U:832`.
The `tools` branch flushes earlier deltas before the calls at `P4:898` / `U:865`.
Non-stream mode collects text internally but returns an error before constructing a successful response when the tool is missing.
No resume-key change is needed.

### 4. The HTTP normalizer currently reads again after DONE

Only successful non-ACP responses get this wrapper.
See `P4:1983`, `U:backend/internal/service/mistral_http.go:795`.
The direct send detaches upstream cancellation for billing at `P4:2010`, `U:backend/internal/service/mistral_http.go:822`.

Current state and flow:

1. The constructor creates `boundedSSELineReader` only for streaming requests.
   See `P4:2063`, `U:backend/internal/service/mistral_http.go:875`.
2. `Read` returns pending bytes before its terminal error.
   See `P4:2071` / `U:883` and `P4:2105` / `U:917`.
3. It accumulates lines until a blank line or reader error.
   A clean EOF can flush a final frame without a newline.
   See `P4:2091` / `U:903` and `P4:2099` / `U:911`.
4. `flushFrame` collects `data:` content and copies an unchanged frame into `pending`.
   Its `[DONE]` branch currently sets no terminal state.
   See `P4:2113` / `U:925` and `P4:2120` / `U:932`.
5. After the caller consumes that frame, the next `Read` calls the upstream reader again.
   A still-open socket can therefore block until another read limit or cancellation.
6. `Close` calls the underlying body once through `sync.Once`.
   See `P4:2247`, `U:backend/internal/service/mistral_http.go:1059`.

The existing `terminal error` field can represent completion with `io.EOF`.
A separate `done bool` is optional and not necessary for this state machine.
When a complete `[DONE]` frame is accepted, copy that frame into `pending`, then set the terminal state.
Drain all pending bytes across small caller buffers. The next empty-buffer read must return `io.EOF` without another source read.
Preserve the original frame bytes, including CRLF and comments.
Do not drain arbitrary source bytes after the marker. They are outside the completed SSE stream.

The least change leaves source closure with the existing callers' deferred `Close` calls.
They now reach those defers immediately because reading returns EOF.
Immediate `n.Close()` after accepting the marker is also safe only after pending bytes are copied.
Do not turn a close error into loss of the already accepted terminal frame.
Keep source closure idempotent.

Cancellation before a complete terminal frame remains an error.
`ReadLine` returns the underlying error directly at `U:backend/internal/service/sse_transport_limits.go:163`.
The normalizer stores it at `P4:2096`, `U:backend/internal/service/mistral_http.go:908`.
It deliberately does not normalize a partial frame on a non-EOF error at `911`.
`T:service:224` already verifies `errors.Is(err, context.Canceled)` for partial JSON.
A terminal marker without a separator must still wait for EOF or its separator.
Do not accept an incomplete marker and hide cancellation.

`upstream_drain` is a shared transport policy, not a usage parser or normalizer field.
`U:backend/internal/pkg/httputil/upstream_drain.go:21` detaches cancellation and records the original client.
At `39`, it starts a bounded drain only after that client cancels.
The default is `180s` at `9`.
`U:backend/internal/repository/http_upstream.go:300` reuses the positive stream interval for this drain.
With a zero interval, this separate disconnect drain still defaults to `180s`.

The transport wraps the body with `cancelOnCloseBody` at `U:backend/internal/repository/http_upstream.go:321`.
Its `Close` cancels the attempt and stops the drain timer at `343`.
The outer tracked body releases the in-flight count at `1522`.
Neither layer extracts usage.
Consumers already process usage before `[DONE]`, including raw Chat at `U:backend/internal/service/openai_gateway_chat_completions_raw.go:400`.
Returning EOF after that marker preserves this accounting and ends a needless drain.
Cancellation before the marker must retain the existing opportunity to read late usage.

### 5. Diagnostic boundaries need cause ownership

| Defect | Exact evidence | Required design boundary |
| --- | --- | --- |
| Scanner cause loss | `P3:1540`, `U:backend/internal/service/mistral_acp_runtime.go:796` reads RPC frames. JSON and ID failures only break at `801` and `818`. It does not inspect `scanner.Err()` before generic close at `842`. | Distinguish clean EOF, scanner read failure, malformed JSON, invalid RPC ID, and deliberate shutdown. Wrap original errors. |
| Process cause loss | `P3:1269`, `U:backend/internal/service/mistral_acp_runtime.go:525` discards `wait()`. The warning at `P3:1285` / `U:541` has no fields. | Capture exit information. Add worker identity, last or active account/request context, and a redacted stderr tail. A worker can serve more than one request, so capture context before cleanup clears the session. |
| First transport cause | `P3:1308`, `U:backend/internal/service/mistral_acp_runtime.go:564` closes pending RPCs once. Later causes cannot replace that first result. | Store a typed transport close cause under the manager lock. Keep later process exit details for the worker log. Do not wait indefinitely for process exit before releasing a failed RPC. |
| Write cause loss | `P3:1299`, `U:backend/internal/service/mistral_acp_runtime.go:555` replaces the stdin write error with a new generic error. | Preserve the write error as an internal cause. |
| RPC message loss | `P3:897`, `U:backend/internal/service/mistral_acp_runtime.go:153` formats only the numeric code. | Include a bounded, redacted `Message` summary. Do not expose `Data` wholesale. |
| Safe error flattening | `P4:1069`, `U:backend/internal/service/mistral_acp.go:1036` reduces context wrappers to bare sentinels and creates `errors.New` for other errors. | Use a redacted error wrapper with `Unwrap`. Preserve `errors.Is` and `errors.As`, including joined causes. |
| Egress cause replacement | `P3:189`, `U:backend/internal/service/mistral_acp_egress.go:183` defaults to aborted. Its defer can replace an existing failure with either context cancellation or aborted. New errors at `243`, `254`, and `312` lose original causes. | Keep the first physical failure. Classify cancellation against the original caller context. A loopback cancellation alone is not caller cancellation. |
| Non-200 read error loss | `P3:257`, `U:backend/internal/service/mistral_acp_egress.go:251` discards the read error. | Keep the observed HTTP status and parsed partial error body. Wrap the read error separately. |
| Pipe close race | `P4:843`, `U:backend/internal/service/mistral_acp.go:810` installs an emit-context callback that closes the pipe with a generic interruption. `finishStep` defers `cancelEmit` at `P3:2224` / `U:1480`. The callback can win before `produce` writes its real error at `P4:925` / `U:892`. | Publish the step/turn cause before canceling emission. Serialize terminal closure through one owner. Use generic interruption only when no concrete cause exists. Preserve caller cancellation separately. |
| Missing correlation | `P4:919`, `U:backend/internal/service/mistral_acp.go:886` logs physical `result.requestID` only. | Add `response_id = turn.requestID`, bridge activation count, and corrective-hint count to failed and completed turn logs. Keep the physical `request_id` field. |
| Caller cancel severity | `P4:923`, `U:backend/internal/service/mistral_acp.go:890` warns for every failure. | If the original caller has `context.Canceled`, use debug or info. Do not downgrade internal aborts because a derived context was canceled. |
| Active-context cancelled stop | `P3:1873`, `U:backend/internal/service/mistral_acp_runtime.go:1129` accepts every stop reason as success. `P4:784`, `U:backend/internal/service/mistral_acp.go:751` defaults to `stop`. | A `cancelled` reply with an active caller is a typed failure. Handle it before normal finish output or `[DONE]`. With a canceled caller, retain its context cause. |

The frozen-tool branch precedes final prompt-result parsing.
See `P3:1826`, `U:backend/internal/service/mistral_acp_runtime.go:1082` and `P3:1848` / `U:1104`.
When a prompt has already closed, inspect its cancelled stop before emitting a frozen batch as successful tool output.
Changing only the later `result.stopReason` branch would miss that case.

The process boundary already returns `wait func() error`.
On Unix, it preserves `cmd.Wait()` at `P2:1191`, `U:backend/internal/service/mistral_acp_proc_unix.go:35`.
`*exec.ExitError` can retain the exit status and signal there.
On Windows, the wait closure returns a plain formatted nonzero code at `P2:1401`, `U:backend/internal/service/mistral_acp_proc_windows.go:175`.
It does not return `*exec.ExitError`.
A cross-platform typed exit-code field therefore needs a small P2 Windows boundary change, or a common process-result contract.
Do not assume a Unix type assertion supplies Windows exit codes.

Redaction already has an owner at `P1:611`, `U:backend/internal/service/mistral.go:337`.
It redacts known credentials, sensitive header overrides, proxy secrets, and generic credential patterns, then limits output to 512 runes.
Egress supplies worker token and paths at `P3:188`, `U:backend/internal/service/mistral_acp_egress.go:182`.
Startup does the same at `P3:950`, `U:backend/internal/service/mistral_acp_runtime.go:206`.
Reuse those values for safe diagnostic text. Keep original causes behind wrappers rather than in formatted client prose.

### ACP failure updates exist, but they are not a Round 2 barrier

Vibe emits `tool_call` and `tool_call_update` with `toolCallId`, `status`, content, raw input, raw output, and tool metadata.
See `V:vibe/acp/session_updates.py:376`, `411`, `685`, `700`, and `738`.
Terminal failures map to `failed`. Completed operations map to `completed`.
The `_meta.tool_name` field is more reliable than the human-readable title.

The current parser keeps only call ID and title for these events.
It omits `status`, `rawInput`, `rawOutput`, and failure content.
See `P3:1619`, `U:backend/internal/service/mistral_acp_runtime.go:875`.
`recordUpdateMetadataLocked` stores ID-to-title only at `P3:1652` / `U:908`.
`applyUpdate` then drops text-empty updates at `P3:1669` / `U:925`.

The source establishes production order inside Core, but no receipt barrier across the two transports.
Core records tool completion observations and then starts the next model action.
See `V:harness/core/src/core/tools/execution/batch.rs:470` and `V:harness/core/src/core/turn.rs:849`, `858`, `886`, `891`.
ACP consumes app-server events from a queue at `V:vibe/app_server/session.py:410`.
A separate task fills that queue at `934`.
ACP then forwards each event at `V:vibe/acp/agent.py:994`, `997`, and `898`.
The next upstream HTTP request has no acknowledgment dependency on the plugin's ACP notification reader.
Therefore a failure update can arrive before Round 2, but the design cannot require that ordering.

Call identity also needs care.
ACP serializes the public effect's `entry.id`, not a separate provider-call field, at `V:vibe/acp/session_updates.py:379`, `413`.
The session projection can retain a different `toolCallId` at `V:vibe/app_server/_session_api_projection.py:683`.
Do not join an arbitrary ACP effect ID to a provider call ID without proving that mapping for that event.

Use trailing tool-result correlation as the primary request-local detector.
Match the immediately preceding assistant call by ID and name.
For native failures, parse `result.type == "error"` and `result.error.name`.
See `V:harness/core/src/core/tools/result.rs:23` and `:93` for the native result serialization.
For `run_typescript`, require its failure prefix, decode its first error object, and validate only an allowed suffix.
Support `Calls, in order:` after that object.
The failure prefix comes from `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:528`.
The same file adds the summary at `:532` and defines its format at `:727`.
Match denied `ToolError` codes and native `tools.file_system.*` or `tools.self.*` paths.
Match `TypeError` only when the corresponding code references `tools.client.*`.
Exclude the active caller MCP namespace and previously handled call IDs.
Add a structured warning only to the matched trailing `role: "tool"` message.
Keep its original result content and ID. Never change `messages[0]`.

This approach rejects ordinary caller output that merely contains error words.
It cannot prove the origin of a successful program that deliberately returns an identical failure-shaped content block.
Core accepts successful returned content blocks at `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:488` through `:496`.
The provider serializer sends only role, call ID, name, and content.
It omits the typed outcome at `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:612` through `:623`.
A strict universal zero-false-trigger guarantee needs trusted outcome and native-operation provenance.
ACP status can corroborate an already matched event, but its timing and ID boundary do not provide that guarantee alone.
For that guarantee, skip hints without trusted evidence rather than guess or wait on an unproved ordering.
The design must state this precision-versus-coverage condition explicitly.

### The streaming response bridge belongs in ACP egress

`serveChat` currently observes upstream chunks and writes their original bytes to Vibe.
See `P3:270`, `U:backend/internal/service/mistral_acp_egress.go:264` and `P3:301` / `U:295`.
`observeACPChunk` owns physical usage and response metadata at `P3:2465`, `U:backend/internal/service/mistral_acp_runtime.go:1721`.
Keep that observation on original chunks, before translation.

The active session owns the MCP namespace and name map.
`initMCPState` maps wire names to original caller names at `P3:535`, `U:backend/internal/service/mistral_acp_mcp.go:206`.
The group comes from `P3:449` / `U:120`, not from the resumed request's new response ID.
Recompute neither the namespace nor collision suffixes in the egress bridge.

Collect complete streamed arguments by choice and tool index before translating a direct caller call.
Require an exact declared caller name and valid object arguments.
Preserve upstream `id`, `model`, and `created` in translated envelopes.
Generate `run_typescript` arguments with its sole `code` field.
Use an explicit `async function main()` and route calls through the active session map.
For an allowed independent batch, use `Promise.all`.
When `parallel_tool_calls=false`, preserve the one-caller-call limit. Do not silently discard excess calls or wrap them in a concurrent program.
The MCP layer already rejects a second concurrent call at `P3:717`, `U:backend/internal/service/mistral_acp_mcp.go:388`.

Keep native `run_typescript` output and nonmatching tool calls on their existing paths.
Only `tools[]` filtering changes on requests at `P3:138`, `U:backend/internal/service/mistral_acp_egress.go:132`.
It currently keeps both `run_typescript` and `search_tool_functions`.
The approved filter keeps only `run_typescript` when caller tools exist.
The custom catalog currently bans only search at `P3:521`, `U:backend/internal/service/mistral_acp_mcp.go:192`.
Strengthen that catalog at its owner, not in Vibe's generated system message.
Cold history emits the problematic tag at `P4:527`, `U:backend/internal/service/mistral_acp.go:494`.
Its rewrite belongs in that builder, with the related escaping rule at `P4:68` / `U:35`.

## Complete existing symbol census

`Change` names an existing boundary that the approved scope must change.
`Keep` names an adjacent contract that should stay intact.
The owner column names the state or module owner, not an assigned agent.
Function signatures omit only the `func` keyword and body.
No interface is declared in the four ACP files.

### Egress: `U:backend/internal/service/mistral_acp_egress.go`

| Symbol or signature | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `errACPUpstreamTruncated error` | Egress | Keep identity | `P3:28`, `U:22` |
| `errACPEgressAborted error` | Egress | Keep identity | `P3:29`, `U:23` |
| `sensitiveHeaderValues(headers http.Header) []string` | Egress | Keep | `P3:32`, `U:26` |
| `mistralModelCard(meta UpstreamModelMetadata) acpModelCard` | Egress | Keep | `P3:42`, `U:36` |
| `(m *mistralACPManager) egressMux() *http.ServeMux` | Manager | Keep routes | `P3:58`, `U:52` |
| `(m *mistralACPManager) workerLocked(capability string) *acpWorker` | Manager lock | Keep | `P3:73`, `U:67` |
| `(m *mistralACPManager) authorizedWorker(r *http.Request) *acpWorker` | Manager lock | Keep authentication | `P3:82`, `U:76` |
| `(m *mistralACPManager) serveModelCard(w http.ResponseWriter, r *http.Request)` | Egress | Keep | `P3:90`, `U:84` |
| `filterMistralEgressTools(body []byte, callerHasTools bool) []byte` | Egress | Change filter | `P3:116`, `U:110` |
| `(m *mistralACPManager) serveChat(w http.ResponseWriter, r *http.Request)` | Egress attempt | Change bridge, hints, liveness, causes | `P3:153`, `U:147` |

There is no egress struct today.
Its `observe` closure is at `P3:270` / `U:264`.
Its settlement defer is at `P3:190` / `U:184`.
These are internal parts of `serveChat`, not independent services.

### MCP: `U:backend/internal/service/mistral_acp_mcp.go`

| Symbol or signature | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `acpMaxMCPToolName = 64` | MCP | Keep | `P3:349`, `U:20` |
| `acpMCPQuietWindow = 60 * time.Millisecond` | MCP batch | Keep | `P3:350`, `U:21` |
| `acpMCPBatchWindow = 150 * time.Millisecond` | MCP batch | Keep | `P3:351`, `U:22` |
| `mistralBase62Alphabet string` | MCP IDs | Keep | `P3:352`, `U:23` |
| `acpDefaultToolSchema json.RawMessage` | MCP | Keep | `P3:356`, `U:27` |
| `acpMCPInitializeResult json.RawMessage` | MCP | Keep | `P3:357`, `U:28` |
| `acpMCPSingleCallRejected json.RawMessage` | MCP batch | Keep | `P3:358`, `U:29` |
| `acpMCPMissingToolResult json.RawMessage` | MCP replies | Keep | `P3:359`, `U:30` |
| `errACPToolBatchClosedResult *acpRPCError` | MCP replies | Keep identity | `P3:360`, `U:31` |
| `acpToolDef struct { Name string; Description string; InputSchema json.RawMessage }` | MCP schema | Keep | `P3:363`, `U:34` |
| `acpToolCall struct { id, name string; arguments json.RawMessage }` | MCP call | Keep | `P3:369`, `U:40` |
| `acpPendingCall struct { call acpToolCall; reply chan json.RawMessage }` | MCP batch | Keep | `P3:374`, `U:45` |
| `mistralToolCallID(seed string) string` | MCP IDs | Keep | `P3:380`, `U:51` |
| `mistralCanonicalJSON(raw []byte) (json.RawMessage, bool)` | MCP values | Keep, reuse | `P3:391`, `U:62` |
| `canonicalACPToolCalls(calls []acpToolCall) []acpToolCall` | Resume calls | Keep | `P3:402`, `U:73` |
| `normalizeACPToolSchema(raw json.RawMessage) (json.RawMessage, error)` | MCP schema | Keep | `P3:416`, `U:87` |
| `acpIdentifier(value string) string` | MCP names | Keep | `P3:430`, `U:101` |
| `acpToolGroup(requestID string) string` | MCP namespace | Keep | `P3:449`, `U:120` |
| `acpWireToolNames(tools []acpToolDef, maxLen int) map[string]string` | MCP names | Keep, reuse map | `P3:460`, `U:131` |
| `(s *acpSession) initMCPState(request *acpTurn) (string, error)` | Session | Change catalog only | `P3:504`, `U:175` |
| `(s *acpSession) stopBatchLocked()` | Session lock | Keep | `P3:553`, `U:224` |
| `(s *acpSession) armBatchTimerLocked(m *mistralACPManager)` | Session lock | Keep | `P3:562`, `U:233` |
| `(s *acpSession) freezeLocked() bool` | Session lock | Keep | `P3:586`, `U:257` |
| `(s *acpSession) removePending(m *mistralACPManager, target *acpPendingCall)` | Session | Keep | `P3:595`, `U:266` |
| `(s *acpSession) frozenCallsLocked() []acpToolCall` | Session lock | Keep | `P3:606`, `U:277` |
| `acpToolReply(content json.RawMessage, found bool) json.RawMessage` | MCP replies | Keep | `P3:614`, `U:285` |
| `beginResumedStep(previous []*acpPendingCall, results map[string]json.RawMessage)` | Resume handoff | Keep | `P3:626`, `U:297` |
| `(s *acpSession) closedErrorLocked() error` | Session lock | Keep | `P3:633`, `U:304` |
| `(m *mistralACPManager) serveMCP(w http.ResponseWriter, r *http.Request)` | Session MCP | Keep admission and reply semantics | `P3:642`, `U:313` |

### Runtime data: `U:backend/internal/service/mistral_acp_runtime.go`

| Symbol and current fields or values | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `acpMaxFrameBytes`, `acpAcquireTimeout`, `acpDrainTimeout`, `acpParkTTL`, `acpMaxPendingUpdateKB` | Runtime | Keep values | `P3:775`, `U:31` through `P3:779`, `U:35` |
| `errACPBusy` | Manager | Keep identity | `P3:783`, `U:39` |
| `errACPDrainTimeout` | Step | Keep identity | `P3:784`, `U:40` |
| `errACPStepLost` | Step | Keep identity | `P3:785`, `U:41` |
| `errACPWorkerStopped` | Worker | Keep fallback identity, add typed cause | `P3:786`, `U:42` |
| `errACPManagerStopped` | Manager | Keep identity | `P3:787`, `U:43` |
| `acpWorkerState uint8` | Manager lock | Keep | `P3:790`, `U:46` |
| `acpWorkerStarting`, `acpWorkerIdle`, `acpWorkerActive`, `acpWorkerParked`, `acpWorkerCleaning`, `acpWorkerRetiring` | Manager lock | Keep state graph | `P3:793`, `U:49` through `P3:798`, `U:54` |
| `acpInitializeParams map[string]any`: protocol `1`, empty client capabilities, Sub2API client info | Runtime | Keep | `P3:801`, `U:57` |
| `acpModelCard`: `maxContextLength int`, `supportsImages, reasoning bool` | Model card | Keep | `P3:809`, `U:65` |
| `acpTurn`: `requestID, model, system, thinking, toolChoice string`, `prompt []json.RawMessage`, `buildColdPrompt func(context.Context) ([]json.RawMessage, error)`, `tools []acpToolDef`, `maxOutputTokens int`, `temperature, topP *float64`, `parallelToolCalls *bool`, `card acpModelCard`, `configHash, prefixHash, resumePrefix string`, `resumeCalls []acpToolCall`, `resumeResults map[string]json.RawMessage`, `account *Account`, `targetURL, apiKey string`, `headers http.Header` | Request | Keep request meaning, reuse response ID | `P3:815`, `U:71` |
| `acpAttempt`: `statusCode int`, `requestID, finishReason, reportedModel, endpoint string`, `headers http.Header`, `usage OpenAIUsage`, `usageKnown bool`, `classified *mistralUpstreamError` | Physical egress | Keep accounting, extend diagnostics only if needed | `P3:839`, `U:95` |
| `acpTurnResult`: `stopReason string`, `usage OpenAIUsage`, `usageKnown bool`, `attempts []acpAttempt`, `requestID string`, `toolCalls []acpToolCall` | Step result | Change bridge/hint count transport | `P3:848`, `U:104` |
| `acpEmitFunc func(ctx context.Context, kind, text string, calls []acpToolCall) error` | Runtime output | Keep output contract. Track activity in step state. | `P3:863`, `U:119` |
| `mistralACPManager`: contexts, cancel functions, `upstream HTTPUpstream`, `root string`, HTTP server and URL, mutex, `command acpCommand`, worker slice, capacity, availability/close channels, wait group, close-once, cleanup error | Runtime | Change duration plumbing and worker diagnostics | `P3:865`, `U:121` |
| `acpRPC`: `JSONRPC string`, `ID, Params, Result json.RawMessage`, `Method string`, `Error *acpRPCError` | RPC transport | Keep wire fields | `P3:882`, `U:138` |
| `acpRPCError`: `Code int`, `Message string`, `Data json.RawMessage` | RPC transport | Change safe formatting, keep typed identity | `P3:891`, `U:147` |
| `acpWrite`: `data []byte`, `ack chan error` | Worker writer | Keep | `P3:899`, `U:155` |
| `acpStderrBuf`: `mu sync.Mutex`, `data []byte` | Worker stderr | Keep bounded buffer | `P3:904`, `U:160` |
| `acpWorker`: context/cancel, stdin, `home, token, cap string`, write/done channels, session pointer, closing/closed flags, stderr, pending RPC map, next ID, model map, state, lease generation, parked time/timer, active profile IDs | Worker | Change stable identity and close/exit diagnostics | `P3:929`, `U:185` |
| `acpRPCResult`: `done chan struct{}`, `reply acpRPC`, `err error`, `installSession *acpSession` | Pending RPC | Keep settlement ownership | `P3:957`, `U:213` |
| `acpUpdate`: `sessionID, kind, text string`, `byteSize int`, `hasUsage bool`, `usage OpenAIUsage`, `toolCallID, toolName string` | Session updates | Change accepted-notification activity. Outcome extension is conditional on the evidence rule above. | `P3:964`, `U:220` |
| `acpSession`: account/config/session IDs, prompt flags, closed/retire flags, prefix hash, events/queued bytes/overflow error, cumulative/reported usage and known flag, prompt result, tool title map, notify channel, MCP token/alias/list/map, single-call flag, pending/frozen batches, call/batch sequences, batch timer/deadline, abort channel, step pointer | Session | Keep MCP/resume state. Add no unbounded history or speculative outcome cache. | `P3:975`, `U:231` |
| `acpStep`: `stepActive bool`, `inFlight int`, `drainDone chan struct{}`, `upstreamCtx context.Context`, `cancelUpstream, cancelEmit context.CancelFunc`, `turn *acpTurn`, `attempts []acpAttempt`, `failure error` | Active request step | Change real-activity state, counters, and cause-before-cancel settlement | `P3:1021`, `U:277` |

The manager fields are exactly `ctx`, `closingCtx`, `cancel`, `cancelClosing`, `upstream`, `root`, `server`, `url`, `mu`, `command`, `workers`, `capacity`, `availCh`, `closedDone`, `wg`, `closeOnce`, and `cleanupError`.
The worker fields are exactly `ctx`, `cancel`, `stdin`, `home`, `token`, `cap`, `write`, `done`, `session`, `closing`, `stderr`, `closed`, `pending`, `nextID`, `models`, `state`, `leaseGen`, `parkedAt`, `parkTimer`, `activePromptID`, and `activeAgentID`.
The session fields are exactly `accountID`, `configHash`, `id`, `promptSent`, `promptCanceled`, `closed`, `retire`, `prefixHash`, `events`, `queuedBytes`, `overflowErr`, `usageReported`, `usageCumulative`, `usageKnown`, `prompt`, `toolCalls`, `notify`, `mcpToken`, `mcpAlias`, `mcpList`, `mcpTools`, `singleCall`, `pendingBatch`, `frozenBatch`, `nextCallSeq`, `batchSeq`, `batchTimer`, `batchDeadline`, `abortCh`, and `step`.

### Runtime functions: `U:backend/internal/service/mistral_acp_runtime.go`

| Signature | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `(r acpTurnResult) measured() bool` | Result | Keep | `P3:857`, `U:113` |
| `(e *acpRPCError) Error() string` | RPC error | Change | `P3:897`, `U:153` |
| `(b *acpStderrBuf) Write(p []byte) (int, error)` | Stderr | Keep 4096-byte tail | `P3:909`, `U:165` |
| `(b *acpStderrBuf) String() string` | Stderr | Keep | `P3:923`, `U:179` |
| `(m *mistralACPManager) startupError(w *acpWorker, err error) error` | Manager | Keep wrapping, reuse redaction | `P3:950`, `U:206` |
| `(s *acpSession) promptClosed() bool` | Session | Keep | `P3:1002`, `U:258` |
| `(s *acpSession) signalLocked()` | Session lock | Keep | `P3:1014`, `U:270` |
| `(m *mistralACPManager) isClosing() bool` | Manager | Keep | `P3:1032`, `U:288` |
| `newMistralACPManager(ctx context.Context, root string, memoryLimitBytes uint64, upstream HTTPUpstream) (*mistralACPManager, error)` | Manager construction | Change duration inputs | `P3:1036`, `U:292` |
| `(m *mistralACPManager) reserveWorkerLocked() *acpWorker` | Manager lock | Change stable diagnostic ID allocation | `P3:1104`, `U:360` |
| `(m *mistralACPManager) startWorker(ctx context.Context, w *acpWorker) (err error)` | Worker start | Keep initialize bound, attach diagnostics | `P3:1111`, `U:367` |
| `acpProviderTOML(apiBase string) string` | Worker config | Keep | `P3:1158`, `U:414` |
| `prepareACPHome(home, token, base, enabled string) ([]string, error)` | Worker isolation | Keep | `P3:1168`, `U:424` |
| `acpRandomHex(size int) (string, error)` | Runtime IDs | Keep | `P3:1238`, `U:494` |
| `(m *mistralACPManager) launchWorker(w *acpWorker, env []string) error` | Worker process | Change wait/write causes and exit log | `P3:1246`, `U:502` |
| `(w *acpWorker) closeTransport(m *mistralACPManager, err error)` | Worker transport | Change typed first cause | `P3:1308`, `U:564` |
| `(w *acpWorker) close(m *mistralACPManager)` | Worker process | Keep bounded close, classify deliberate close | `P3:1330`, `U:586` |
| `(m *mistralACPManager) removeWorker(w *acpWorker)` | Manager | Keep cleanup | `P3:1349`, `U:605` |
| `(m *mistralACPManager) signalAvailLocked()` | Manager lock | Keep | `P3:1368`, `U:624` |
| `(m *mistralACPManager) stopParkTimerLocked(w *acpWorker)` | Manager lock | Keep | `P3:1375`, `U:631` |
| `(m *mistralACPManager) retireLocked(w *acpWorker)` | Manager lock | Keep | `P3:1382`, `U:638` |
| `(s *acpSession) resumeMatches(request *acpTurn, calls []acpToolCall) bool` | Session lock | Keep key | `P3:1387`, `U:643` |
| `removeACPHome(home string) error` | Worker files | Keep | `P3:1404`, `U:660` |
| `(w *acpWorker) send(ctx context.Context, message acpRPC) (bool, error)` | Worker writer | Change stopped-error propagation as needed | `P3:1424`, `U:680` |
| `(w *acpWorker) sendAsync(message acpRPC)` | Worker writer | Keep queue contract, retain diagnostic close cause | `P3:1450`, `U:706` |
| `(w *acpWorker) takePending(id uint64) *acpRPCResult` | Manager lock | Keep | `P3:1463`, `U:719` |
| `(w *acpWorker) failPending(id uint64, err error)` | Manager lock | Keep | `P3:1469`, `U:725` |
| `(w *acpWorker) rpc(m *mistralACPManager) (startCall func(context.Context, string, any, *acpRPCResult) (bool, bool, error), call func(context.Context, string, any, *acpSession) error)` | RPC transport | Keep RPC contract, propagate typed close causes | `P3:1477`, `U:733` |
| `(w *acpWorker) read(m *mistralACPManager, stdout io.Reader)` | Worker reader | Change scanner/protocol cause handling | `P3:1540`, `U:796` |
| `parseACPUsage(raw json.RawMessage) (OpenAIUsage, bool)` | Usage | Keep | `P3:1589`, `U:845` |
| `parseACPSessionUpdate(params json.RawMessage) (acpUpdate, error)` | Update parser | Keep text/usage shape, extend only for chosen evidence fields | `P3:1611`, `U:867` |
| `(s *acpSession) recordUpdateMetadataLocked(update acpUpdate)` | Session lock | Keep usage/title contract | `P3:1647`, `U:903` |
| `(w *acpWorker) applyUpdate(m *mistralACPManager, update acpUpdate)` | Session lock | Change liveness before text-empty return | `P3:1660`, `U:916` |
| `(s *acpSession) stepCancelLocked() context.CancelFunc` | Session lock | Change cause-before-cancel plumbing | `P3:1693`, `U:949` |
| `(s *acpSession) installID(sessionID string) error` | Session lock | Keep early-update ordering | `P3:1704`, `U:960` |
| `(s *acpSession) stepFailureLocked(step *acpStep) error` | Session lock | Keep failure priority | `P3:1726`, `U:982` |
| `(s *acpSession) sealStepLocked(step *acpStep, result *acpTurnResult) error` | Session lock | Change count fold, keep usage fold | `P3:1736`, `U:992` |
| `(s *acpSession) stopForClose() context.CancelFunc` | Session lock | Keep abort, retain close cause | `P3:1769`, `U:1025` |
| `(m *mistralACPManager) runTurn(ctx context.Context, request *acpTurn, emit acpEmitFunc) (result acpTurnResult, err error)` | Turn | Change activity idle and cancelled stop | `P3:1780`, `U:1036` |
| `(m *mistralACPManager) acquireTurn(ctx context.Context, step *acpStep) (*acpWorker, *acpSession, []*acpPendingCall, string, error)` | Manager | Keep ownership, resume match, pool policy | `P3:1878`, `U:1134` |
| `(w *acpWorker) writeProfile(m *mistralACPManager, dir, name, ext, content string, active *string) error` | Worker profiles | Keep | `P3:2006`, `U:1262` |
| `(m *mistralACPManager) startColdStep(ctx context.Context, worker *acpWorker, sess *acpSession, step *acpStep, system string) (retErr error)` | Cold setup | Change configured setup bound | `P3:2025`, `U:1281` |
| `(m *mistralACPManager) claimCleanupLocked(w *acpWorker) *acpSession` | Manager lock | Keep | `P3:2139`, `U:1395` |
| `(m *mistralACPManager) retireParkedLocked(w *acpWorker)` | Manager lock | Keep | `P3:2151`, `U:1407` |
| `(m *mistralACPManager) expireParked(w *acpWorker, gen uint64)` | Park timer | Keep | `P3:2158`, `U:1414` |
| `(m *mistralACPManager) runCleanup(worker *acpWorker, sess *acpSession)` | Manager | Keep | `P3:2166`, `U:1422` |
| `(m *mistralACPManager) cleanupSession(worker *acpWorker, sess *acpSession) (bool, error)` | Session cleanup | Keep existing 10-second bound | `P3:2185`, `U:1441` |
| `(s *acpSession) claimPromptCancelLocked() string` | Session lock | Keep | `P3:2207`, `U:1463` |
| `(w *acpWorker) cancelPrompt(id string)` | Worker | Keep | `P3:2215`, `U:1471` |
| `(m *mistralACPManager) finishStep(ctx context.Context, worker *acpWorker, sess *acpSession, step *acpStep, result *acpTurnResult, err *error, park bool)` | Step | Change terminal cause publication, keep drain/park contract | `P3:2222`, `U:1478` |
| `acpAddUsage(a, b OpenAIUsage) OpenAIUsage` | Usage | Keep | `P3:2273`, `U:1529` |
| `acpMaxUsage(a, b OpenAIUsage) OpenAIUsage` | Usage | Keep | `P3:2277`, `U:1533` |
| `acpSubUsage(a, b OpenAIUsage) OpenAIUsage` | Usage | Keep | `P3:2281`, `U:1537` |
| `(w *acpWorker) cleanup(m *mistralACPManager, ctx context.Context, sessionID string, promptDone <-chan struct{}) error` | Worker cleanup | Keep | `P3:2285`, `U:1541` |
| `(m *mistralACPManager) close(ctx context.Context) error` | Manager shutdown | Keep | `P3:2322`, `U:1578` |
| `(s *acpSession) beginEgress(affinity string) (*acpStep, bool)` | Session lock | Keep active-step and affinity check | `P3:2367`, `U:1623` |
| `(s *acpSession) admitAttempt(m *mistralACPManager, step *acpStep, attempt acpAttempt) (int, bool)` | Session | Keep attempt limits, connect activity if needed | `P3:2374`, `U:1630` |
| `(s *acpSession) finishAttempt(m *mistralACPManager, step *acpStep, index int, attempt acpAttempt, err error)` | Session | Change cause propagation, keep drain accounting | `P3:2400`, `U:1656` |
| `(w *acpWorker) answerCallback(m *mistralACPManager, message acpRPC)` | Permission boundary | Keep current admission contract | `P3:2428`, `U:1684` |
| `observeACPChunk(attempt *acpAttempt, data []byte)` | Physical attempt | Keep original-input observation | `P3:2465`, `U:1721` |

### Request and output data: `U:backend/internal/service/mistral_acp.go`

| Symbol and current fields or values | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `maxMistralACPPromptBytes = 15 << 20` | Request builder | Keep | `P4:63`, `U:30` |
| `mistralToollessSystemGuard string` | Request builder | Keep | `P4:64`, `U:31` |
| `mistralHistoryTagPattern *regexp.Regexp` | History escaping | Change with cold tag rewrite | `P4:68`, `U:35` |
| `errMistralStreamInterrupted error` | Stream | Keep fallback identity | `P4:69`, `U:36` |
| `errMistralRequiredToolMissing error` | Tool requirement | Keep identity | `P4:70`, `U:37` |
| `mistralEffortOrder []string` | Model effort | Keep | `P4:79`, `U:46` |
| `mistralRequestState`: mutex, `started time.Time`, `turn acpTurnResult`, `firstTokenMs *int`, `model, upstreamModel string`, `usedACP, returnedHTTPError, accountTest, retry, walletFallback bool` | Gateway request | Keep billing/fallback state | `P4:113`, `U:80` |
| `mistralClientInputError struct { err error }` | Input boundary | Keep | `P4:166`, `U:133` |
| `mistralRuntime`: mutex, `manager *mistralACPManager`, `ready chan struct{}`, `result func() (*mistralACPManager, error)`, `cancel context.CancelFunc`, `closed bool` | Service runtime | Keep lazy-start ownership | `P4:201`, `U:168` |
| `mistralACPBody`: embedded `*io.PipeReader`, `cancel context.CancelFunc`, `done <-chan struct{}`, `once sync.Once` | Stream body | Keep close contract, connect writer stop | `P4:744`, `U:711` |

### Request and output functions: `U:backend/internal/service/mistral_acp.go`

| Signature | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `mistralModelMetadata(account *Account, model string) (UpstreamModelMetadata, bool)` | Model metadata | Keep | `P4:75`, `U:42` |
| `mistralCoerceEffort(meta UpstreamModelMetadata, known bool, effort string) (string, bool)` | Model effort | Keep | `P4:84`, `U:51` |
| `(s *mistralRequestState) claimRetry() bool` | Request lock | Keep | `P4:126`, `U:93` |
| `(s *mistralRequestState) recordFirstToken(milliseconds int)` | Request lock | Keep semantic timing | `P4:136`, `U:103` |
| `withMistralRequestState(ctx context.Context, state *mistralRequestState) context.Context` | Request context | Keep | `P4:144`, `U:111` |
| `ensureMistralRequestState(ctx context.Context, body []byte) (context.Context, *mistralRequestState)` | Request context | Keep | `P4:148`, `U:115` |
| `validateMistralResponsesHistory(body []byte) error` | Responses ingress | Keep | `P4:156`, `U:123` |
| `(e *mistralClientInputError) Error() string` | Input error | Keep | `P4:168`, `U:135` |
| `(e *mistralClientInputError) Unwrap() error` | Input error | Keep | `P4:169`, `U:136` |
| `mistralClientError(format string, args ...any) error` | Input error | Keep | `P4:171`, `U:138` |
| `mistralErrorResponse(status int, headers http.Header, errType string, code int, message string) *http.Response` | HTTP error boundary | Keep | `P4:176`, `U:143` |
| `mistralClientErrorResponse(account *Account, message string) *http.Response` | HTTP input boundary | Keep | `P4:196`, `U:163` |
| `(s *OpenAIGatewayService) mistralACPRuntime(ctx context.Context) (*mistralACPManager, error)` | Lazy runtime | Change duration construction inputs | `P4:212`, `U:179` |
| `(s *OpenAIGatewayService) closeMistralRuntime()` | Service shutdown | Keep | `P4:266`, `U:233` |
| `(s *OpenAIGatewayService) beginMistralForward(ctx context.Context, c *gin.Context, account *Account, started time.Time, model string, result **OpenAIForwardResult, forwardErr *error) (context.Context, func())` | Forward lifecycle | Keep | `P4:294`, `U:261` |
| `escapeMistralHistoryTags(value string) string` | Cold history | Change tag treatment with builder | `P4:312`, `U:279` |
| `mistralACPToolChoice(raw json.RawMessage) (string, string, error)` | Request validation | Keep | `P4:318`, `U:285` |
| `(s *OpenAIGatewayService) buildMistralACPTurn(ctx context.Context, account *Account, req *mistralChatRequest, bodyLen int) (acpTurn, error)` | Request builder | Change cold history rendering | `P4:359`, `U:326` |
| `normalizeMistralContent(raw json.RawMessage) (any, string, []string)` | Request content | Keep | `P4:570`, `U:537` |
| `normalizeMistralToolCalls(raw json.RawMessage) ([]mistralChatToolCall, []acpToolCall, bool)` | Request calls | Keep | `P4:607`, `U:574` |
| `mistralACPConfigHash(turn acpTurn) string` | Resume config | Keep choice in key | `P4:640`, `U:607` |
| `(s *OpenAIGatewayService) mistralACPImage(ctx context.Context, account *Account, rawURL string) (string, string, error)` | Images | Keep | `P4:658`, `U:625` |
| `(s *OpenAIGatewayService) downloadMistralACPImage(ctx context.Context, account *Account, rawURL string) ([]byte, error)` | Images | Keep | `P4:690`, `U:657` |
| `mistralToolCallsJSON(calls []acpToolCall, stream bool) []map[string]any` | Caller output | Keep | `P4:724`, `U:691` |
| `mistralChatEnvelope(requestID, object string, created int64, model string, choice, usage map[string]any) map[string]any` | Caller output | Keep | `P4:736`, `U:703` |
| `(b *mistralACPBody) Close() error` | Stream body | Keep cancellation/join, stop new writer/ticker | `P4:751`, `U:718` |
| `mistralACPFinishReason(result acpTurnResult) string` | Successful output | Keep successful mappings. Reject cancelled earlier. | `P4:767`, `U:734` |
| `(s *OpenAIGatewayService) forwardViaMistralACP(ctx context.Context, account *Account, state *mistralRequestState, req *mistralChatRequest, bodyLen int, targetURL, bearerToken string, stream bool, preparedHeaders http.Header) (*http.Response, *mistralUpstreamError, error)` | Turn production | Change serialized keepalive, pre-output/non-stream guard, resumed requirement, logs, close race | `P4:787`, `U:754` |
| `(s *OpenAIGatewayService) mistralACPErrorResponse(ctx context.Context, account *Account, state *mistralRequestState, firstErr error) (*http.Response, *mistralUpstreamError, error)` | Pre-output error boundary | Keep status/fallback rules and typed cause access | `P4:1003`, `U:970` |
| `mistralSafeTurnError(account *Account, err error) error` | Safe error boundary | Change wrapping | `P4:1069`, `U:1036` |
| `ctxErrorOf(err error) error` | Error helper | Retire its flattening use or preserve wrapped causes | `P4:1080`, `U:1047` |
| `(s *OpenAIGatewayService) finalizeMistralForward(state *mistralRequestState, c *gin.Context, account *Account, result **OpenAIForwardResult, forwardErr *error)` | Billing and Ops | Keep usage and WebSocket response ID | `P4:1089`, `U:1056` |
| `(s *AccountTestService) testMistralConnection(c *gin.Context, account *Account, model, prompt string) error` | Admin evaluation | Keep | `P4:1149`, `U:1116` |

The nested producer signature is `produce func(turnCtx context.Context, turn *acpTurn) ([]byte, error)` at `P4:814` / `U:781`.
Its `writeSSE`, `writeDelta`, and `emit` closures are at `P4:833` / `U:800`, `P4:840` / `U:807`, and `P4:857` / `U:824`.
They share `writer`, readiness, withheld output, and terminal state.
Give that state one owner when adding comments or changing terminal closure.

### HTTP stream parts: `U:backend/internal/service/mistral_http.go`

| Symbol or signature | Owner | Scope | Dual anchors |
| --- | --- | --- | --- |
| `(s *OpenAIGatewayService) sendMistralCCUpstreamRequest(ctx context.Context, c *gin.Context, account *Account, targetURL string, body []byte, stream bool, token, userAgent string, preparedHeaders http.Header) (*http.Response, error)` | Lane selection | Keep routing/fallback | `P4:1893`, `U:705` |
| `mistralLaneUserAgent(c *gin.Context, mode, userAgent string) string` | HTTP lane | Keep | `P4:1993`, `U:805` |
| `(s *OpenAIGatewayService) sendMistralUpstream(ctx context.Context, c *gin.Context, account *Account, targetURL string, body []byte, stream bool, token, userAgent, affinity string, preparedHeaders http.Header) (*http.Response, error)` | Direct HTTP | Keep profile and disconnect drain | `P4:2009`, `U:821` |
| `mistralCCResponseNormalizer`: `source io.ReadCloser`, `reader *boundedSSELineReader`, `pending bytes.Buffer`, `seenTools map[int]bool`, `reverse map[string]string`, `terminal error`, `closeOnce sync.Once`, `closeErr error` | Direct HTTP body | Change terminal marker state | `P4:2052`, `U:864` |
| `newMistralCCResponseNormalizer(source io.ReadCloser, stream bool, reverse map[string]string, cfg *config.Config) *mistralCCResponseNormalizer` | Direct HTTP body | Keep construction contract | `P4:2063`, `U:875` |
| `(n *mistralCCResponseNormalizer) Read(p []byte) (int, error)` | Direct HTTP body | Change no-read-after-DONE settlement | `P4:2071`, `U:883` |
| `(n *mistralCCResponseNormalizer) flushFrame(frame []byte) error` | Direct HTTP body | Change DONE recognition | `P4:2113`, `U:925` |
| `(n *mistralCCResponseNormalizer) normalize(body []byte) ([]byte, bool, error)` | Direct HTTP body | Keep | `P4:2146`, `U:958` |
| `(n *mistralCCResponseNormalizer) normalizeChoice(choice map[string]json.RawMessage) bool` | Direct HTTP body | Keep reasoning, IDs, finish mapping | `P4:2169`, `U:981` |
| `(n *mistralCCResponseNormalizer) Close() error` | Direct HTTP body | Keep once-only source close | `P4:2247`, `U:1059` |
| `(s *AccountTestService) doMistralAccountTestUpstream(request *http.Request, account *Account) (*http.Response, error)` | Admin routing | Keep | `P4:2254`, `U:1066` |
| `(s *OpenAIGatewayService) doMistralWSBridgeRequest(ctx context.Context, c *gin.Context, account *Account, body []byte, originalModel, token string) (*http.Response, error)` | WebSocket bridge | Keep conversion boundary | `P4:2275`, `U:1087` |
| `errMistralChatStreamTruncated error` | WebSocket bridge | Keep identity | `P4:2311`, `U:1123` |
| `errMistralChatStreamNoFinish error` | WebSocket bridge | Keep identity | `P4:2312`, `U:1124` |
| `mistralChatResponsesBody`: `source io.ReadCloser`, `reader *boundedSSELineReader`, `parser openAICompatSSEFrameParser`, `state *apicompat.ChatCompletionsToResponsesStreamState`, `account *Account`, `cacheReasoning func([]apicompat.ResponsesStreamEvent)`, `pending bytes.Buffer`, `sawFinish bool`, `terminal error` | WebSocket bridge body | Keep | `P4:2317`, `U:1129` |
| `(b *mistralChatResponsesBody) Read(p []byte) (int, error)` | WebSocket bridge body | Keep comment skip and error identity | `P4:2329`, `U:1141` |
| `(b *mistralChatResponsesBody) handleFrame(frame openAICompatSSEFrame)` | WebSocket bridge body | Keep finish validation | `P4:2357`, `U:1169` |
| `(b *mistralChatResponsesBody) fail(err error, emit bool)` | WebSocket bridge body | Keep | `P4:2398`, `U:1210` |
| `(b *mistralChatResponsesBody) writeEvents(events []apicompat.ResponsesStreamEvent)` | WebSocket bridge body | Keep | `P4:2409`, `U:1221` |
| `(b *mistralChatResponsesBody) Close() error` | WebSocket bridge body | Keep source close | `P4:2423`, `U:1235` |

### Service composition and existing interfaces

| Existing boundary | Owner | Scope | Anchors |
| --- | --- | --- | --- |
| `OpenAIGatewayService.mistral mistralRuntime` | Gateway | Keep field | `P4:2507`, `U:backend/internal/service/openai_gateway_service.go:468` |
| `OpenAIGatewayService.cfg *config.Config` | Gateway | Reuse | Upstream-only declaration at `U:backend/internal/service/openai_gateway_service.go:475`. Plugin construction caller: `P4:231`. |
| `OpenAIGatewayService.httpUpstream HTTPUpstream` | Gateway | Reuse | Upstream-only declaration at `U:backend/internal/service/openai_gateway_service.go:483`. Plugin construction caller: `P4:231`. |
| `(s *OpenAIGatewayService) CloseOpenAIWSPool()` | Gateway shutdown | Keep Mistral shutdown hook | Declaration `U:backend/internal/service/openai_gateway_service.go:754`. Hook `P4:2515`, `U:759`. |
| `HTTPUpstream` interface | Shared transport | Keep | `U:backend/internal/service/http_upstream_port.go:11`. Used by `P3:1036` / `U:backend/internal/service/mistral_acp_runtime.go:292`. |
| `Do(req *http.Request, proxyURL string, accountID int64, accountConcurrency int) (*http.Response, error)` | Shared transport | Keep | Upstream interface `U:backend/internal/service/http_upstream_port.go:13`. ACP use `P3:225` / `U:backend/internal/service/mistral_acp_egress.go:219`. |
| `DoWithTLS(req *http.Request, proxyURL string, accountID int64, accountConcurrency int, profile *tlsfingerprint.Profile) (*http.Response, error)` | Shared transport | Keep | Upstream interface `U:backend/internal/service/http_upstream_port.go:23`. ACP continues using `Do`. |

## 6. Existing-test audit

### No existing test asserts the prohibited old contracts

The conflict list is empty for the approved behavior changes.
No current assertion requires retained `search_tool_functions`, literal cold `<tool_calls>`, a resumed required-tool bypass, or a generic worker-stopped error.
No current test treats `stopReason: cancelled` with an active caller as successful output.
The normalizer tests do not require another source read after `[DONE]`.

The close cases below are easy to misclassify:

| Test | Current assertion | Disposition |
| --- | --- | --- |
| `TestMistralACPEgressFailures`, `T:runtime:417` | Lines `562`–`565` filter a fixture containing `bash` and `run_typescript`. It expects only `run_typescript`. The fixture contains no search tool. | Keep. Add search-tool input to test the newly changed filter. |
| `TestMistralACPMCPBatchAndResume`, `T:runtime:568` | Lines `572`, `599`, `603` resume a request with omitted tool choice and return text with `stop`. | Keep. This is automatic mode, not required mode. |
| `TestMistralACPSessionReplyOrdering`, `T:runtime:1597` | Lines `1604`–`1613` expect permission outcome `cancelled` for a stale session. | Keep. Permission outcome is not a prompt stop reason. |
| `TestMistralACPCallCancellation`, `T:runtime:1617` | Lines `1623`, `1640`, `1648` require caller cancellation/deadline identity. | Keep. Internal cancellations must not replace these causes. |
| `TestMistralACPEgressFailures`, `T:runtime:417` | Line `493` says an internal early close is not caller cancellation. Line `511` requires real caller cancellation identity. Line `547` forbids DONE after truncation. | Keep all three. Stronger cause handling must preserve them. |
| `TestMistralHTTPLanePayloadAndNormalizer`, `T:service:177` | Lines `224`–`226` require cancellation identity on partial JSON. | Keep. Add terminal-marker tests beside it. |
| `TestMistralGatewayACPAndResponsesBridge`, `T:service:563` | Lines `649`–`651` test length, refusal, and tool-call finish mappings only. Lines `675`–`679` reject successful completion after truncation. | Keep. There is no cancelled-stop success assertion. |
| `TestMistralParseACPSessionUpdateContentShapes`, `T:runtime:619` | Lines `624`–`625` expect only `hi` and `hm` from message/thought chunks. | Keep. Tool-update content must not leak into assistant text. |

### Existing runtime and service coverage

All runtime test functions and their relevance:

| Test function | T:runtime line | Result for this scope |
| --- | --- | --- |
| `TestMistralACPFakeAgent` | `123` | Reuse subprocess entry. It is a fake, not real Vibe. |
| `TestMistralACPPoolLifecycle` | `366` | Keep authentication, tool-less filtering, usage, IDs, cleanup, and shutdown. |
| `TestMistralACPEgressFailures` | `417` | Reuse real loopback stalls, DONE-close race, truncation, billing, cancellation, and redaction. |
| `TestMistralACPMCPBatchAndResume` | `568` | Reuse automatic resume and deterministic MCP IDs/names. |
| `TestMistralParseACPSessionUpdateContentShapes` | `619` | Keep array-shaped tool updates separate from message chunks. |
| `TestMistralACPProvisionerAndGLIBC` | `628` | Installer/archive behavior. No changed assertion. |
| `TestMistralACPInstallStatusMarkerAndDeletion` | `939` | Install status/marker behavior. Keep. |
| `TestMistralACPMarkerWriteFailureStopsReprobe` | `988` | Marker failure behavior. Keep. |
| `TestMistralACPAdminInstallReplacesBrokenBinary` | `1018` | Admin replacement behavior. Keep. |
| `TestMistralACPRequestTimeFallbackDownloads` | `1057` | Lazy provisioning behavior. Keep. |
| `TestMistralACPConcurrencyRelativeDataDirAndCancel` | `1071` | Install ownership and waiter cancellation. Keep. |
| `TestMistralACPReplacementGuardsAndRemoteSource` | `1129` | Runtime replacement behavior. Keep. |
| `TestMistralACPFreshInstallOwnershipAndLocalFailure` | `1214` | Install ownership and local errors. Keep. |
| `TestMistralACPInstallKeepsStatError` | `1281` | Original filesystem error identity. Keep. |
| `TestMistralACPProbeCancelAndCancelDuringSmoke` | `1307` | Provisioning cancellation. Keep. |
| `TestMistralACPPathFirst` | `1362` | PATH precedence. Keep. |
| `TestMistralACPPathReplacementAndCancellation` | `1430` | Probe cache and cancellation. Keep. |
| `TestMistralACPZipProgressAndCopyProgress` | `1456` | Archive progress and copy errors. Keep. |
| `TestMistralACPLinuxGLIBCActivationFixtures` | `1546` | Private loader activation. Keep. |
| `TestMistralACPSessionReplyOrdering` | `1597` | Keep early session-ID installation and permission ordering. |
| `TestMistralACPCallCancellation` | `1617` | Keep pre-start, active, deadline, and shutdown behavior. |
| `TestMistralACPLazyStartAndClose` | `1655` | Keep shared startup and concurrent close. |
| `TestMistralACPPrivateLoaderFollowsExecutable` | `1688` | Loader path behavior. Keep. |

All service test functions:

| Test function | T:service line | Result for this scope |
| --- | --- | --- |
| `TestMistralHTTPLanePayloadAndNormalizer` | `177` | Extend only streaming DONE/cancellation coverage. Keep direct HTTP payload, reasoning, and ID rules. |
| `TestMistralWalletFallbackAndRateLimits` | `289` | Keep lane fallback and budget holds. |
| `TestMistralErrorSlotAndRetryAfter` | `330` | Keep classification slot and request restoration. |
| `TestMistralLaneStateAndModelLimits` | `357` | Keep eligibility and model limits. |
| `TestMistralCatalogPricingAndMetadata` | `444` | Keep metadata, prices, and supported fields. |
| `TestMistralGatewayACPAndResponsesBridge` | `563` | Keep summed physical billing, last-attempt client usage, WebSocket response ID, and truncation handling. |
| `TestMistralQuotaProbeAndAdminHooks` | `682` | Quota/policy only. Keep. |
| `TestMistralOfficialEligibilityAndSubscription403` | `778` | Quota eligibility only. Keep. |
| `TestMistralBackgroundBalanceCheckWorker` | `846` | Background quota checks only. Keep. |
| `TestMistralChannelMonitorValidationAndQuotaFetcher` | `1038` | Monitor behavior only. Keep. |
| `TestMistralBackoffExpiry` | `1265` | Quota backoff only. Keep. |
| `TestMistralPartialBillingObservations` | `1287` | Partial quota endpoint results, not ACP token billing. Keep. |

### Reuse the existing fakes before adding helpers

| Existing capability | Exact anchors | Use or limitation |
| --- | --- | --- |
| In-memory SSE response and complete sample stream | `T:runtime:37`, `41` | Reuse for framing, metadata, usage, and DONE tests. |
| Test-binary fake ACP launcher | `T:runtime:47`, `62`, `123` | Reuse subprocess lifecycle. The shell wrapper skips Windows. |
| Isolated gateway and HTTP responder injection | `T:runtime:71` | Inject slow, failing, fragmented, or still-open bodies at the real upstream boundary. |
| Turn send and result collection | `T:runtime:87`, `91` | Reuse non-stream assertions. Streaming timing tests should read the actual response body incrementally. |
| Wire logs and captured files | `T:runtime:105`, `116`, `164`, `198` | Count RPCs and session reuse. No need for another fake protocol. |
| Serialized fake RPC output | `T:runtime:166` | Reuse for notification/reply ordering and malformed-frame modes. |
| Early permission callbacks | `T:runtime:212`, `T:runtime:1597` | Reuse current-session and stale-session ordering. |
| Prompt cancellation and hold mode | `T:runtime:234`, `275` | Hold mode returns cancelled only after cancellation. Add a distinct unsolicited-cancel mode. |
| Text and thought shapes | `T:runtime:278` | Reuse withheld text/reasoning tests. |
| Secret-bearing RPC failure | `T:runtime:285`, `T:service:652` | Reuse redaction and typed RPC error checks. |
| Concurrent MCP calls and resumed results | `T:runtime:290`, `304`, `568` | Reuse batching and automatic continuation. Extend the fake for required/forced continuations. |
| Multiple physical attempts | `T:runtime:330`, `T:service:569` | Reuse original-input billing and per-turn bridge/hint count aggregation. |
| Immediate loopback close on DONE | `T:runtime:344` | Retain. It reproduces the success-close race. |
| Early loopback abort | `T:runtime:351`, `T:runtime:491` | Reuse internal-abort classification. |
| Stall and final-marker fixtures | `T:runtime:440`, `448`, `456` | Reuse active socket behavior. Existing stall-after-DONE coverage is ACP egress, not the direct HTTP normalizer. |
| Wait-entry barrier context | `T:runtime:723` | Reuse deterministic cancellation synchronization. |
| Read/write function adapter | `T:runtime:735` | Inject read errors and fragmentation without another reader class. |
| Bounded channel receive | `T:runtime:741` | Reuse asynchronous completion checks. |
| Isolated config and install cleanup | `T:runtime:754`, `762` | Set test durations/config before manager construction. |
| Probe hold and process-exit check | `T:runtime:770`, `794` | Probe hold affects `--version`, not `session/new`. Add a fake RPC stall mode for setup tests. |
| Count helper and release transport | `T:runtime:802`, `876`, `881` | Reuse provisioning cases if the process-result contract changes. |
| Shared service upstream stub | `T:service:32`, `40`, `54`, `162` | Captures requests and bodies. Reuse for request filtering, hints, metadata, and direct HTTP normalization. |

Every fake prompt first emits an unrelated failed tool update at `T:runtime:273`.
Its ID is `t1`, its content is `SyntaxError`, and it does not identify a matched native operation.
This must not fail a turn or trigger a corrective hint.
The fake currently does not interpret `run_typescript`, assemble tool-call argument deltas, or execute a generated program.
Its ordinary egress request contains only a `bash` schema at `T:runtime:334`.
Extend that fake request/response path for bridge tests. Do not mistake a string assertion for real Vibe program execution.
The fake currently has no active-turn process-exit, malformed-stdout, setup-stall, or periodic-activity mode.
Add those modes to this existing fake rather than create a second harness.

### Required coverage gaps and test ownership

| Behavior | Test owner and decisive checks |
| --- | --- |
| Cold history and catalog | Runtime suite. Capture the fake's actual prompt/profile boundary. Verify caller history meaning, literal-tag escaping, and declared MCP routes. Avoid whole prompt prose matching. |
| Egress request filter | Runtime suite. Include search, native, run_typescript, no caller tools, absent tools, and required choice. Verify only the intended tool surface changes. Verify `messages[0]` remains byte-identical. |
| Response bridge | Runtime suite at egress boundary. Split names/arguments across chunks. Check exact declared names, collision maps, single and concurrent calls, false parallel mode, preserved metadata, and unchanged physical usage. |
| Corrective hints | Runtime suite at outgoing request boundary. Cover each structured native/nested failure, summary suffix, matching IDs/code, stale errors, ordinary caller outputs, and successful failure-shaped output. State the trusted-evidence condition explicitly. |
| Activity and keepalive | Runtime suite. Observe real streamed comments after output. Verify upstream bytes and metadata-only ACP notifications refresh liveness. Verify comments do not refresh it. Verify clean stop and no concurrent frame corruption. |
| Pre-output, setup, and non-stream idle | Runtime suite. Stall `session/new`, config replies, first output, withheld required text, and non-stream completion. Check zero-disable and caller cancellation. |
| All four consumer contracts | Service suite. Feed valid comments through raw Chat, both `scanCCStream` converters, and the WebSocket wrapper. Check timer reset where a timer exists. Assert no extra semantic event or completion. |
| Diagnostic causes | Runtime suite. Inject scanner errors, malformed RPC frames, process exit, stdin write failure, non-200 body read failure, and secrets. Use `errors.Is`/`errors.As` and structured log fields. |
| Pipe-close race | Runtime suite. Block an incremental reader, then cause a concrete step failure. Verify that concrete cause reaches the body and no DONE appears. Retain caller-cancel identity. |
| Cancelled stop | Runtime suite. Fake an active-context cancelled prompt result in both output modes, including a frozen batch. Verify failure and no success terminal. Keep normal caller-cancel cases. |
| Resumed tool choice | Runtime suite. Same required/forced configuration must need a new call. Missing calls fail without released text. Automatic resume keeps existing immediate text behavior. Changed choice must miss the parked key. |
| Direct HTTP DONE | Service suite beside `T:service:177`. Use a body that remains open after a complete marker. Read with small buffers. Verify terminal bytes, immediate EOF, no extra source read, once-only close, pre-marker cancellation identity, and preserved pre-marker usage. |

### Peripheral suites have no changed behavioral assertion

| Suite | Audited entry anchors | Impact |
| --- | --- | --- |
| Handler | `T:handler:25` `TestMistralGatewayModelsAndRetrieve`, `101` `TestMistralACPAdminEndpoints` | Catalog filtering and runtime install/status endpoints. No stream, hint, tool-choice, or error-chain assertion changes. |
| Repository | `T:repo:52` `TestMistralSchedulerMetadataProjection`, `83` `TestMistralQuotaSnapshotPersistence`, `138` `TestMistralMergeLockedExtra`, `169` `TestMistralCleanupSQLHooks`, `213` `TestMistralProxyInvalidationAndExpiryCleanup` | Quota state and SQL only. No code change needed. |
| UI | Account form at `T:UI:166`, runtime field at `254`, quota cell at `522`, monitor at `678` | Tests cover form payloads, runtime status/progress, polling, quota display, and monitor UI. No stream or prompt contract. Keep all assertions. |
| Build | `T:build:199` `test_combined_build`, `261` `test_standalone_build`, `324` `test_failures_stop_publication`, `397` `test_uninitialized_submodule` | Tests use synthetic plugin files and check patch order, discovery, staging, build flags, and publication. They do not pin P3/P4 contents or the manager signature. |
| Installer | `T:installer:28` `TestMain`, `101` `TestDockerHelper`, `389` `TestSelection`, `422` `TestRequestReadyRejectsRedirect`, `441` `TestInstallTransaction`, `519` `TestRejectionBeforeReplacement`, `571` `TestEntryAndEmbeddedPayload`, `609` `TestVersionParsing`, `635` `TestVersionProbeFailures`, `662` `TestConfirmation`, `681` `TestVersionWarningDecision`, `723` `TestEndpoint`, `741` `TestNativeInstallation`, `833` `TestAppleInstallation`, `877` `TestTerminalLocaleAndPlainInput` | Server installer behavior, not ACP turn behavior. Keep. A typed ACP child exit change belongs to runtime process tests, not this installer suite. |
| Test runner | `plugins/sub2api-mistral-provider/tests/support.py:11`, `:27`, `:50`, `:62` | Stages all native service tests together and selects discovered function names. New runtime/service tests enter the existing native groups. No runner change required. |

## Related specifications

- `.trellis/spec/engineering/architecture.md`: Give each state and contract one owner. Repair behavior at that owner.
- `.trellis/spec/engineering/errors-and-logging.md`: Preserve original causes and safe diagnostic context.
- `.trellis/spec/engineering/testing.md`: Test observable behavior. Reuse fakes. Do not assert production source or prompt/log prose.
- `.trellis/spec/plugins/mistral-provider.md`: Keep platform scope, runtime isolation, and shutdown behavior.
- `.trellis/spec/plugins/delivery-and-patches.md`: Keep tests flat and outside patches. Use the shared build entrypoint.
- `.trellis/spec/languages/go.md`: Format changed Go files and use the established checks during implementation.

## Caveats / Not Found

This assignment checked source and test contracts. It did not run builds, tests, live models, or real accounts.
Use `python3 scripts/build.py` for implementation checks. Do not run raw Go commands in the source archive.

No native switch or egress system-message rewrite is part of this scope.
Keep Vibe's generated `messages[0]` and the client text `Upstream response stream was interrupted` unchanged.
Ordinary HTTP `/v1/responses` shared conversion changes remain outside this assignment.
The consumer trace above verifies compatibility only.

ACP updates cannot serve as a guaranteed pre-Round-2 failure barrier.
Structural result matching alone cannot prove a universal zero-false-trigger claim.
The design must use the trusted-evidence condition above or narrow that guarantee to the tested structural cases.

The temporary applied source root was `/tmp/design-census.cXgCf7/source/`.
The temporary directory and source archive were moved to Trash after the citation check.
The original `/tmp/design-census.cXgCf7` path no longer exists.
