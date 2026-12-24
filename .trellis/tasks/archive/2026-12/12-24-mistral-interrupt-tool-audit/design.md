# Technical Design: Mistral Plugin ACP Consistency, Liveness, and Diagnostics

## 1. Architecture and Scope Boundaries

All production changes stay strictly inside `plugins/sub2api-mistral-provider/patches/` (`P2`, `P3`, `P4`) and flat test files under `plugins/sub2api-mistral-provider/tests/` (`test_mistral_acp_runtime_test.go`, `test_mistral_service_test.go`). No upstream shared gateway protocol file outside `mistral` hooks, no other plugin, and no UI file (`P6`) is modified.

Authoritative Stage 2 hook-injected references are [stage2-wire-and-anchor-reference.md](research/stage2-wire-and-anchor-reference.md) and [compliant-5item-live-eval.md](research/compliant-5item-live-eval.md). Full archival provenance lives in [design-census-and-exact-anchors.md](research/design-census-and-exact-anchors.md), [vibe-cli-native-prompt-controls.md](research/vibe-cli-native-prompt-controls.md), [acp-bridge-and-hint-wire-facts.md](research/acp-bridge-and-hint-wire-facts.md), and [compliant-5item-harness-source.md](research/compliant-5item-harness-source.md) (omitted from JSONL auto-injection solely because each exceeds Trellis's 32 KiB per-file / 128 KiB total hook cap, with all Stage-2-required facts consolidated in `stage2-wire-and-anchor-reference.md`).

`Add-on A` is not applicable. `Add-on B` is bound because changes touch compiled Go server binaries, Unix/Windows child process wait boundaries (`P2`), and external `vibe-acp 3.2.0` runtime control.

## 2. End-to-End Data Flows

### 2.1 ACP Tool Consistency (R1.1–R1.5)

```text
Caller Chat/Responses/Messages request
  -> buildMistralACPTurn (P4:359, U:mistral_acp.go:326)
       R1.1: cold history renders prior assistant calls as explicit historical records
             referencing active session MCP wire paths (no raw <tool_calls>[...] tags)
  -> initMCPState (P3:504, U:mistral_acp_mcp.go:175)
       R1.2: <sub2api_tool_catalog> (via Vibe native system_prompt_id) explicitly bans
             bash/read_file/write_file/edit/tools.file_system.*/tools.self.*/tools.client.*
             and directs all calls through run_typescript -> tools.<group>.<wire> (tools.mcp_sub2api_<12-hex>.<wire>)
  -> vibe-acp 3.2.0 -> POST /w/{cap}/v1/chat/completions -> serveChat (P3:153, U:mistral_acp_egress.go:147)
       R1.3: filterMistralEgressTools (P3:116) keeps ONLY run_typescript when callerHasTools
             (drops search_tool_functions and native schemas; leaves messages[0] byte-identical)
       R1.5: applyEgressCorrectiveHints inspects trailing role:"tool" results correlated by
             tool_call_id + name to immediately preceding assistant.tool_calls; appends note
             ONLY to newly matched failed tool results (never messages[0] or user text)
  -> upstream Mistral SSE -> serveChat relay (P3:265, U:mistral_acp_egress.go:259)
       1. observeACPChunk runs on original upstream bytes first (preserves billing/metadata)
       2. R1.4: streaming bridge forwards reasoning/content and run_typescript/search_tool_functions
          immediately; buffers delta.tool_calls ONLY when an exact declared caller tool name
          appears (via sess.mcpAlias + inverse sess.mcpTools)
       3. On complete JSON object arguments:
            - single eligible call -> async function main() { return await tools.<group>.<wire>(<args>); }
            - multiple eligible calls & parallel_tool_calls != false -> async function main() { return await Promise.all([...]); }
            - multiple calls & parallel_tool_calls == false -> forward original multi-call SSE unchanged
          Emits run_typescript tool_call preserving upstream id, model, created, finish_reason:"tool_calls", [DONE]
          Truncated/incomplete tool args before [DONE] never synthesize a bridged call
```

**Exact R1.1 cold history rule (`P4:527`, `U:mistral_acp.go:494`)**:
- `buildColdPrompt` runs ONLY on cold sessions (whose `group`, bare `sess.mcpAlias`, and `sess.mcpTools` are initialized from `request.requestID` and `request.tools` at `P3:509,512,514,535`). `buildMistralACPTurn` MUST compute the identical namespace and length limit as `initMCPState`:
  - `group := acpToolGroup(turn.requestID)` (`P3:449,455,509`, returns the complete group `"mcp_sub2api_<12-hex>"` using 6 digest bytes = 12 hex chars; 24 chars for production UUIDs — ALREADY includes `"mcp_"`, while `initMCPState` strips `"mcp_"` at `P3:512` to store the 20-char bare server alias `"sub2api_<12-hex>"` in `sess.mcpAlias`)
  - `wireByCaller := acpWireToolNames(turn.tools, acpMaxMCPToolName-len(group)-1)` (`P3:460,497,514`, length limit `64 - len(group) - 1 = 39` for UUIDs; already returns `callerName -> wireName` with zero inversion)
  - Active TypeScript connector route: `"tools." + group + "." + wireByCaller[record.name]` (matches `initMCPState`'s `"tools." + group + "." + wireName` at `P3:510,536` and yields `tools.mcp_sub2api_<12-hex>.<wireName>` with NO extra `"mcp_"` prefix).
- Replace `\n<tool_calls>...` with `\n<historical_tool_call name="tools.<group>.<wireName>" id="..."><arguments>...</arguments></historical_tool_call>` (or when a historical call is not in `wireByCaller`, keep its original name under `<historical_tool_call name="..." unavailable="true">`), updating `mistralHistoryTagPattern` (`P4:68`) and `escapeMistralHistoryTags` (`P4:312`) to escape `<historical_tool_call>` and `<arguments>` tags too. No literal `<tool_calls>` JSON array is emitted.

**Exact R1.4 streaming bridge rules (`P3:265`, `U:mistral_acp_egress.go:259`)**:
- Owner: `serveChat` via one local `acpEgressBridge` state per physical SSE attempt (only instantiated when `callerHasTools && sess != nil && sess.mcpAlias != ""` and upstream returns `text/event-stream`; non-SSE responses pass through unchanged).
- Immutability & inverse map: `sess.mcpAlias`, `sess.mcpTools` (`wireName -> callerName`), and `sess.singleCall` are populated by `initMCPState` before session publication (`P3:1997`) and remain immutable for the session lifetime. `newACPEgressBridge(sess)` builds a local `callerToWire` map from `sess.mcpTools` once per attempt, explicitly excluding reserved `"run_typescript"` and `"search_tool_functions"` (race-free, zero extra fields on `acpSession`).
- State machine (`bridgeMode`: `undecided` -> `pass` | `bridging`):
  - **Ordering invariant**: `observeACPChunk` (`P3:2465`) ALWAYS runs FIRST on the original unsplit upstream `data:` bytes so billing, `finishReason`, `reportedModel`, and `requestID` reflect the true upstream response.
  - **Immediate text/reasoning relay & mixed-chunk splitting**:
    - Pure text/reasoning/role chunks (no `delta.tool_calls` and no held terminal `finish_reason`) forward immediately once in source order in all modes.
    - When a chunk during `undecided`/`bridging` contains BOTH non-empty text/reasoning (`content`, `reasoning_content`, or `role`) AND `delta.tool_calls` (or a terminal `finish_reason` while tool frames are held): immediately emit a cloned **text-only SSE frame** (`tool_calls` deleted from `delta`, `finish_reason: null`) once in source order, and hold ONLY the cloned **tool-only SSE frame** (`content` and `reasoning_content` deleted from `delta`) in `held`. Never delay text/reasoning until `[DONE]`, and never allow fallback to duplicate already-emitted text.
  - **Prefix-aware fragmented tool-name resolution**:
    - Accumulate `delta.tool_calls` by `choice.index` (`0`) and tool `index` (`id`, concatenated `name`, concatenated `arguments` string) inside `calls map[int]*acpBridgedCall`, while capturing latest non-empty envelope `id`, `model`, `created`, `usage`, and `finish_reason`.
    - After updating `calls`, evaluate every buffered call `c`:
      1. If `c.name == "run_typescript"` or `c.name == "search_tool_functions"`: immediately switch to `pass` and flush `held` verbatim.
      2. If `c.name` is NOT an exact key in `callerToWire`:
         - Stay undecided/pending ONLY if `c.arguments == ""` AND `c.name` is a prefix of at least one key in `callerToWire` (e.g., `"re"` before `"ad"` for declared `"read"`).
         - Otherwise (name assembly finished via non-empty `c.arguments`, or `c.name` matches no declared caller prefix such as `"read_file"` or `"run_"` when undeclared): immediately switch to `pass` and flush `held` verbatim.
      3. When all observed calls are exact keys in `callerToWire`: remain in `bridging`.
  - **Strict `[DONE]` finalization vs missing-marker EOF**:
    - Bridge synthesis triggers **ONLY upon receiving an actual complete `data: [DONE]` marker** (`done == true`).
    - On clean EOF WITHOUT `data: [DONE]` (`done == false`): NEVER synthesize a bridged call, NEVER synthesize `finish_reason: "tool_calls"`, and NEVER emit `data: [DONE]`. Flush any remaining `held` tool frames verbatim (without `[DONE]`) and let `P3:314` record `errACPUpstreamTruncated`, preserving measured physical usage.
    - On complete `data: [DONE]` (`done == true`) when `len(held) > 0`:
      - Sort buffered calls by tool `index` ascending and validate EVERY call has an exact key in `callerToWire` and valid JSON object arguments (via existing `mistralCanonicalJSON` `P3:391` + JSON object check; empty/truncated strings fail validation).
      - If `finishReason == "length"`, OR `sess.singleCall && len(calls) > 1`, OR any call fails validation: flush `held` verbatim followed by `data: [DONE]\n\n` (zero dropped calls, zero duplicated text because mixed-frame text was already emitted once).
      - Otherwise synthesize ONE `run_typescript` SSE chunk (`async function main() { return await tools.mcp_<sess.mcpAlias>.<wire>(<args>); }` or `Promise.all([...])` for multiple calls, where `sess.mcpAlias` is the bare `sub2api_<12-hex>` server alias from `P3:512` so `"tools.mcp_" + sess.mcpAlias + "." + wire` matches `"tools." + group + "." + wire`) preserving original `id`, `model`, `created` (`time.Now().Unix()` only if upstream omitted it), `choices[0].index = 0`, `delta.tool_calls = [{index:0, id:<firstCallID or non-empty>, type:"function", function:{name:"run_typescript", arguments:<JSON {"code":...}>}}]`, `finish_reason: null`, followed by terminal choice chunk with `finish_reason: "tool_calls"`, any preserved upstream `usage` chunk, and one `data: [DONE]\n\n`. Increment `step.bridgeActivations` under `m.mu`.

**Exact R1.5 correlated corrective warning rules (`P3:153`, `U:mistral_acp_egress.go:147`)**:
- Runs on outgoing `messages[]` in `serveChat` ONLY when `callerHasTools && sess != nil` and `len(messages) >= 2`.
- Locate the contiguous trailing block of `role: "tool"` messages and its immediately preceding `role: "assistant"` message. Build `callByID` from that assistant's `tool_calls` (`id` -> `{name, arguments}`).
- Check and update `step.hintedToolCallIDs` and `step.correctiveHints` under `m.mu` so concurrent egress/runtime accesses remain race-free.
- For each trailing `role: "tool"` message whose `tool_call_id` is not yet in `step.hintedToolCallIDs`:
  - Require exact `call, ok := callByID[toolCallID]` and matching `msg.name == call.name` (when `msg.name != ""`).
  - Extract tool result text from either JSON string `content` or array-of-parts `content` (`[{"type":"text","text":"..."}]`).
  - Match ONLY these three structured failure patterns:
    1. **Direct native tool error**: `call.name` is NOT `"run_typescript"` and NOT `"search_tool_functions"` (e.g., `bash`, `read_file`, `write_file`, `edit`, `git_bash`, `powershell`), and full JSON parse of extracted text has `result.type == "error"` and `result.error.name` in `{"InvalidToolCall", "tool_denied", "permission_denied"}`.
    2. **Nested `run_typescript` native denial**: `call.name == "run_typescript"`, extracted text has exact prefix `"run_typescript failed:"`, decoding the first JSON object via `json.NewDecoder` (allowing trailing `\n\nCalls, in order:` or logs) yields `name == "ToolError"`, `code` in `{"tool_denied", "permission_denied"}`, and `tool` starting with `"tools.file_system."` or `"tools.self."` (explicitly excluding `"tools.mcp_sub2api_"`).
    3. **Nested `run_typescript` `tools.client.*` TypeError**: `call.name == "run_typescript"`, extracted text has exact prefix `"run_typescript failed:"`, first decoded JSON object has `name == "TypeError"`, AND the matched assistant call's `code` argument references `"tools.client."`.
  - On match: record `toolCallID` in `step.hintedToolCallIDs` and increment `step.correctiveHints` under `m.mu`, and append one concise routing note naming `"tools.mcp_" + sess.mcpAlias + ".<tool_name>(args)"` (using bare `sess.mcpAlias` = `sub2api_<12-hex>` with one `mcp_` prefix, yielding `tools.mcp_sub2api_<12-hex>.<tool_name>(args)`) and the sorted active caller tool names to that `role: "tool"` message's `content` (appending `\n\n<note>` for string `content`, or adding a `{"type":"text","text":note}` block for array `content`, preserving original content and `tool_call_id`). Never modify `messages[0]`, user messages, or earlier history turns.
- **Precision-versus-coverage boundary (known upstream limit)**: Vibe's Mistral serializer omits typed `outcome`/`isError` (`V:.../adapters/mistral.py:612`), and ACP `tool_call_update` has neither a pre-Round-2 arrival barrier nor a guaranteed ID match to provider `tool_call_id` (`V:vibe/acp/session_updates.py:379`, `_session_api_projection.py:683`). Therefore request-local structural matching rejects ordinary caller output containing error strings, while accepting the documented limit that a hypothetical successful `run_typescript` program intentionally returning a forged failure envelope cannot be distinguished from a real runtime error without upstream provenance.

### 2.2 Activity-Driven Keepalive and Reused Timeouts (R2.1–R2.2)

```text
OpenAIGatewayService.mistralACPRuntime (P4:231, U:mistral_acp.go:198)
  -> resolves idleInterval := anthropicNativeStreamInterval(s.cfg)
              keepaliveInterval := mistralACPKeepaliveInterval(s.cfg, idleInterval)
  -> passes (idleInterval, keepaliveInterval) into newMistralACPManager (P3:1036)

During an ACP turn:
  1. Cold setup (startColdStep, P3:2025):
       When idleInterval > 0, derive setupCtx, cancel := context.WithTimeout(ctx, idleInterval)
       across session/new + session/set_config_option RPCs (when idleInterval == 0, no timeout wrapper).
       On setup timeout, fail with wrapped errACPIdleTimeout / context.DeadlineExceeded (classified as server timeout, not caller cancel).
  2. Physical upstream body read (serveChat, P3:285):
       Keep existing shared HTTPUpstreamProfileDefault ResponseHeaderTimeout on m.upstream.Do.
       After response headers arrive, when idleInterval > 0, arm a per-attempt time.AfterFunc(idleInterval, ...)
       that records errACPUpstreamIdleTimeout on the attempt and cancels/closes resp.Body.
       Reset that per-attempt timer ONLY on non-zero bytes read from resp.Body (never on ACP updates or keepalives).
  3. Cross-boundary turn signals (acpTurnSignals, owned by forwardViaMistralACP, attached via turn.signals *acpTurnSignals):
       - Pointer field on acpTurn stays nil during value copies (buildMistralACPTurn, mistralACPConfigHash) so zero
         go vet copylocks risk exists. Direct runTurn callers with nil turn.signals auto-initialize step.signals.
       - Lifetime spans from turn creation through sess.step = nil (P3:1765), emit cancellation callback, keepalive
         goroutine join (<-keepaliveDone), produce exit, and mistralACPBody.Close().
       - 100% lock-free atomics (lastActivity atomic.Int64 unix nano; firstCause atomic.Pointer[error] with CAS
         first-write-wins) so neither keepalive ticks nor pipe-close callbacks ever acquire m.mu during I/O.
       - lastActivity updated ONLY by:
           (a) non-zero upstream bytes read in serveChat (P3:285)
           (b) accepted current-session notifications in applyUpdate (P3:1660, BEFORE text-empty return; stale sessions rejected first)
           (c) attempt admission / session start / resume handoff
         NEVER updated by : keepalive\n\n writes.
  4. Active-turn idle watchdog (runTurn, P3:1780):
       Covers pre-first-output wait, required-tool withholding, active streaming, and non-streaming produce.
       When idleInterval > 0, check remaining time since step.signals.lastActivityTime(); if elapsed >= idleInterval while
       caller ctx is still active, call step.signals.recordCause(errACPIdleTimeout), then cancel upstream and emit
       (which unblocks any blocked pw.Write immediately via writer.abort), and fail the turn cleanly.
  5. Serialized SSE keepalive and deadlock-free close (acpStreamWriter in forwardViaMistralACP, P4:833):
       Receives (pw, signals, idleInterval, keepaliveInterval) at construction.
       Starts keepalive goroutine ONCE when markStarted() transitions started false->true after first semantic chunk
       (so comments never release raw Chat refusal buffer, never satisfy startedStream/firstTokenMs, and never leak
       during required-tool withholding).
       Each tick reads signals.lastActivityTime() lock-free; if idleInterval <= 0 || time.Since(last) < idleInterval,
       calls writeFrame([]byte(": keepalive\n\n")) without ever touching signals.lastActivity.
       writeFrame holds writeMu only around one complete SSE frame write (emit or keepalive) after checking !closed,
       preventing comment/JSON interleaving.
       abort(err) sets closed=true, cancels keepaliveCtx, and calls pw.CloseWithError(err) via closeOnce WITHOUT
       acquiring writeMu — immediately unblocking any in-flight pw.Write in emit or keepalive with io.ErrClosedPipe
       (zero deadlock even when downstream stops reading).
       finishSuccess(finalFrames...) cancels keepaliveCtx and waits on waitKeepalive() first, then acquires writeMu,
       checks !closed, writes terminal finish/usage/[DONE] frames, sets closed=true, and closes pw cleanly via closeOnce.
       produce's defer always ensures abort (if not cleanly finished) AND waitKeepalive() complete before closing done.
       mistralACPBody.Close() cancels turnCtx and closes pr.Close() first (unblocking any pw.Write), then waits on done.
```

**Keepalive cadence formula (`mistralACPKeepaliveInterval`)**:
- If `cfg == nil`: default matches `config.go:2717` (`10s`).
- If `cfg.Gateway.StreamKeepaliveInterval <= 0`: return `0` (keepalive disabled).
- Otherwise `cadence = time.Duration(cfg.Gateway.StreamKeepaliveInterval) * time.Second`.
- If `idleInterval > 0 && cadence > idleInterval/2`: cap `cadence = idleInterval / 2` (prevents `30s` idle + `30s` keepalive race at first tick without an artificial `1s` floor that would break sub-second unit tests; guard `if cadence <= 0 { cadence = 1 }`).

### 2.3 Diagnostic Cause Chain, Pipe Ordering, Logs, and `cancelled` Stop (R3.1–R3.4)

```text
Worker process exit (P2:1191 Unix / P2:1401 Windows -> P3:1269 launchWorker)
  -> Windows wait returns acpExitCodeError(code) implementing ExitCode() int (matches stdlib *exec.ExitError on Unix)
  -> acquireTurn binds w.lastAccountID and w.lastResponseID under m.mu (preserved across session cleanup)
  -> launchWorker extracts exit_code via cross-platform interface{ ExitCode() int } and redacted exit_error via
     waitErr.Error() (includes Unix signal text without importing Unix-only syscall.WaitStatus in untagged code)
  -> closes transport with typed cause if not already closed; logs structured "Mistral ACP worker exited unexpectedly"
     with worker_id, exit_code, exit_error (redacted), account_id, response_id, stderr (redacted tail)

Worker stdout reader (P3:1540 read) & stdin writer (P3:1299)
  -> Distinguish & wrap exact first close cause in worker.closeTransport(m, cause):
       - scanner.Err() != nil -> wrap scanner error (e.g., bufio.ErrTooLong >16 MiB or I/O error)
       - malformed JSON -> wrap json decode error
       - invalid RPC ID -> typed invalid-RPC-ID error
       - clean EOF (scanner finished with nil Err) -> errACPWorkerStopped (or deliberate close if w.closing)
       - stdin write failure -> wrap write error
  -> Stored once on w.closeErr under m.mu; pending RPCs fail with that first typed cause

RPC, Egress & Safe Error Wrapping
  -> acpRPCError.Error() (P3:897): "vibe-acp rpc error <code>: <redacted bounded Message>" (omit suffix when Message empty)
  -> serveChat (P3:189): preserve first physical failure; classify cancellation strictly against step.callerCtx
     (bound in runTurn from its caller turnCtx parameter, distinct from internal step.upstreamCtx and loopback r.Context();
     loopback client cancel alone stays internal errACPEgressAborted, not caller context.Canceled)
  -> serveChat non-200 body read (P3:257): retain both HTTP status + partial parsed body + wrapped body-read error
  -> mistralSafeTurnError (P4:1069): return &mistralRedactedError{safe: redacted, cause: err} so Error() returns safe text
     while Unwrap() preserves original errors.Is / errors.As (and joined drain/transport causes)

Pipe-Close Precedence & Log Correlation (P3:1676, P3:1693, P3:1769, P3:2224, P4:843, P4:919)
  -> EVERY cancellation producer publishes its concrete cause via step.signals.recordCause(err) (atomic CAS first-write-wins,
     preserving any earlier physical failure) BEFORE invoking cancelEmit():
       1. applyUpdate queue overflow (P3:1676 -> stepCancelLocked P3:1693) publishes sess.overflowErr
       2. stopForClose (P3:1769), worker closeTransport (P3:1308), manager close (P3:2332) publish closeErr / stopped sentinel
       3. runTurn idle watchdog publishes errACPIdleTimeout
       4. finishAttempt (P3:2400) and finishStep (P3:2222) publish first physical/step error
  -> acpStreamWriter owns terminal pipe close once via closeOnce + signals.cause():
       - On emit cancel callback (context.AfterFunc on emitCtx): inspect caller turnCtx.Err() first, then signals.cause();
         only fall back to errMistralStreamInterrupted if neither caller ctx nor recorded concrete cause exists; call writer.abort(err)
       - On produce exit: stop/join keepalive, then finishSuccess (on nil error) or abort(concrete turn error)
  -> Turn failure & completion logs (P4:919, P4:931): include response_id (turn.requestID), request_id (physical upstream ID),
     bridge_activations, corrective_hints; log failure at debug when errors.Is(callerCtx.Err(), context.Canceled), warn otherwise

Unsolicited cancelled stop reason (P3:1826, P3:1873, P4:767)
  -> In runTurn, when prompt has closed (checked BEFORE returning frozenBatch as successful tool output):
       if prompt stopReason == "cancelled":
         if caller ctx.Err() != nil -> return caller ctx.Err()
         else -> return errACPPromptCancelled (typed error; never map to finish_reason:"stop" or [DONE])
```

### 2.4 Peripheral Fixes (R4.1–R4.2)

- **R4.1 (`P4:861`, `U:mistral_acp.go:828`)**: Keep the `resumed` event branch as a no-op notification and remove `toolSeen = true`. Because `mistralACPConfigHash` (`P4:650`) already includes `turn.toolChoice`, `auto`->`required` starts cold, `auto`->`auto` has `requireTool == false` (immediate streaming unchanged), and `required`->`required` / `forced`->`forced` resumes now enforce a new tool call in the current HTTP request (returning `errMistralRequiredToolMissing` without flushing withheld text if absent).
- **R4.2 (`P4:2071`, `P4:2120`, `U:mistral_http.go:883,932`)**: In `mistralCCResponseNormalizer.flushFrame`, when the frame's `data:` payload equals `"[DONE]"`, copy the frame bytes into `n.pending` and set `n.terminal = io.EOF`. In `Read`, drain all `n.pending` bytes across arbitrary small caller buffers, then return `0, n.terminal` (`io.EOF`) immediately without issuing another `n.reader.ReadLine()`. Keep pre-marker `ReadLine` error storage intact (`P4:2096`) so cancellation before a complete `[DONE]` frame preserves `errors.Is(err, context.Canceled)` and `Close()` stays idempotent.

## 3. Abstraction and Boundary Census

### 3.1 Added Types and Helpers (Complete Census, Each Justified)

#### 3.1a Added Types and Sentinels

| Item | File (Patch) | Owner & Lifetime | Fields / Signature | Why parameters/closures cannot replace it |
| --- | --- | --- | --- | --- |
| `acpExitCodeError` | `mistral_acp_proc_windows.go` (`P2`) | Windows proc wait boundary; per exited process | `type acpExitCodeError uint32` with `Error() string` and `ExitCode() int` | Matches stdlib `*exec.ExitError.ExitCode() int` across OSes without Windows-specific parsing in `mistral_acp_runtime.go`. |
| `acpBridgedCall` | `mistral_acp_egress.go` (`P3`) | Element inside `acpEgressBridge.calls`; single physical SSE attempt | `index int`, `id, name, arguments string` | Accumulates fragmented tool call ID, name, and argument chunks per tool `index` across SSE lines. |
| `acpEgressBridge` | `mistral_acp_egress.go` (`P3`) | Single physical SSE egress attempt inside `serveChat` | `alias string`, `callerToWire map[string]string`, `singleCall bool`, `mode uint8`, `metaID, metaModel string`, `metaCreated int64`, `held [][]byte`, `calls map[int]*acpBridgedCall`, `usageChunk []byte`, `finishReason string` | Tracks multi-chunk SSE streaming tool-call accumulation, prefix viability, mixed-chunk splitting, and fallback flush across `Read` iterations. |
| `acpTurnSignals` | `mistral_acp_runtime.go` (`P3`) | Created by `forwardViaMistralACP` (or lazily by `runTurn` if nil); lives through `emit` abort, keepalive join, `produce` exit, and `mistralACPBody.Close()` | `lastActivity atomic.Int64`, `firstCause atomic.Pointer[error]` | Transfers lock-free real-activity timestamps and first-write-wins failure causes from runtime producers to `acpStreamWriter` without holding `m.mu` during I/O, surviving `sess.step = nil` (`P3:1765`) and avoiding `go vet copylocks` on value-copied `acpTurn`. |
| `acpStreamWriter` | `mistral_acp.go` (`P4`) | Single streaming ACP turn inside `forwardViaMistralACP` | `writeMu sync.Mutex`, `pw *io.PipeWriter`, `signals *acpTurnSignals`, `idleInterval, keepaliveInterval time.Duration`, `started, closed atomic.Bool`, `closeOnce sync.Once`, `cancelKeepalive context.CancelFunc`, `keepaliveDone chan struct{}` | Coordinates serialized complete frames (`writeMu`) separately from non-blocking `abort` (`closeOnce` + `pw.CloseWithError`) and keepalive lifecycle so `emit`, keepalive ticks, `produce`, and `mistralACPBody.Close()` never interleave frames or deadlock. |
| `mistralRedactedError` | `mistral_acp.go` (`P4`) | Returned error boundary from `mistralSafeTurnError` | `safe string`, `cause error` with `Error() string`, `Unwrap() error` | Required by Go's `errors.Is`/`errors.As` interface so client prose stays redacted while internal error chains survive. |
| `errACPIdleTimeout`, `errACPUpstreamIdleTimeout`, `errACPPromptCancelled` | `mistral_acp_runtime.go` (`P3`) | Package-level error sentinels | `errors.New(...)` | Typed `errors.Is` classification for timeouts and unsolicited runtime cancellation. |

#### 3.1b Added Helpers and Methods (One Distinct Responsibility Each)

| Symbol & Signature | File (Patch) | Responsibility |
| --- | --- | --- |
| `newACPEgressBridge(sess *acpSession) *acpEgressBridge` | `mistral_acp_egress.go` (`P3`) | Builds `callerToWire` from immutable `sess.mcpTools` excluding reserved native tool names. |
| `(b *acpEgressBridge) feedChunk(rawLine []byte) (emitNow [][]byte)` | `mistral_acp_egress.go` (`P3`) | Processes one SSE `data:` frame: splits mixed text+tool frames immediately, checks prefix viability, buffers candidate tool frames, or switches to `pass` and returns flushed frames. |
| `(b *acpEgressBridge) finalize(sawDone bool) (emitFinal [][]byte, bridged bool)` | `mistral_acp_egress.go` (`P3`) | On `sawDone == true` with valid calls (and `!singleCall` multi-call, `finishReason != "length"`), emits bridged `run_typescript` + `finish_reason:"tool_calls"` + usage + `[DONE]`; on `sawDone == false` or ineligible batch, flushes held tool frames verbatim without synthesizing `[DONE]`. |
| `applyEgressCorrectiveHints(body []byte, sess *acpSession, step *acpStep, mu *sync.Mutex) ([]byte, int)` | `mistral_acp_egress.go` (`P3`) | Correlates trailing `role: "tool"` errors to preceding assistant calls across the 3 structured classes, dedups via `step.hintedToolCallIDs` under `mu`, and appends routing notes only to matched tool messages. |
| `(s *acpTurnSignals) touch(now time.Time)` / `lastActivityTime() time.Time` / `recordCause(err error)` / `cause() error` | `mistral_acp_runtime.go` (`P3`) | Nil-safe lock-free atomic read/write accessors for real-activity timestamp and first-write-wins failure cause. |
| `mistralACPKeepaliveInterval(cfg *config.Config, idleInterval time.Duration) time.Duration` | `mistral_acp.go` (`P4`) | Resolves effective keepalive cadence from `Gateway.StreamKeepaliveInterval` (default `10s`, `0` disables, capped at `idleInterval/2` when both positive). |
| `(w *acpStreamWriter) writeFrame(frame []byte) error` / `markStarted()` / `abort(err error)` / `finishSuccess(finalFrames ...[]byte) error` / `waitKeepalive()` | `mistral_acp.go` (`P4`) | Owns serialized frame writes, single-start activity-gated keepalive ticker, non-blocking `closeOnce` error abort, ordered success drain + terminal writes, and goroutine join. |

### 3.2 Changed Existing Symbols

| Symbol | Dual Anchors | Change Summary |
| --- | --- | --- |
| Windows `wait` closure | `P2:1401`, `U:mistral_acp_proc_windows.go:175` | Return `acpExitCodeError(code)` for nonzero exit codes. |
| `filterMistralEgressTools` | `P3:116`, `U:mistral_acp_egress.go:110` | Keep only `run_typescript` when `callerHasTools`; drop `search_tool_functions`. |
| `(m *mistralACPManager) serveChat` | `P3:153`, `U:mistral_acp_egress.go:147` | Add Round-2 correlated hint pass, streaming response bridge (after `observeACPChunk`), per-attempt body read idle timer, real-activity touch, non-200 body-read cause wrap, and first-failure preservation. |
| `(s *acpSession) initMCPState` | `P3:504`, `U:mistral_acp_mcp.go:175` | Strengthen `<sub2api_tool_catalog>` wording to explicitly ban native/file_system/self/client paths; keep `sess.mcpAlias` and `sess.mcpTools` immutable after setup. |
| `acpTurn` | `P3:815`, `U:mistral_acp_runtime.go:71` | Add pointer field `signals *acpTurnSignals` (nil during value copies; set by `forwardViaMistralACP` before `runTurn`). |
| `acpTurnResult` | `P3:848`, `U:mistral_acp_runtime.go:104` | Add `bridgeActivations int`, `correctiveHints int`. |
| `mistralACPManager` & `newMistralACPManager` | `P3:865,1036`, `U:mistral_acp_runtime.go:121,292` | Accept and store `idleTimeout time.Duration`, `keepaliveInterval time.Duration`, and monotonic worker ID counter `nextWorkerID uint64`. |
| `acpRPCError.Error` | `P3:897`, `U:mistral_acp_runtime.go:153` | Append bounded redacted `Message` summary when non-empty. |
| `acpWorker` | `P3:929`, `U:mistral_acp_runtime.go:185` | Add `id uint64`, `closeErr error`, `lastAccountID int64`, `lastResponseID string`. |
| `acpStep` | `P3:1021`, `U:mistral_acp_runtime.go:277` | Add `signals *acpTurnSignals`, `bridgeActivations, correctiveHints int`, `hintedToolCallIDs map[string]struct{}`, `callerCtx context.Context`. |
| `reserveWorkerLocked`, `launchWorker`, `closeTransport`, `send`, `read` | `P3:1104,1246,1308,1424,1540` | Assign stable worker ID; capture exit code + redacted exit error + stderr tail + context in exit log; inspect `scanner.Err()` and wrap distinct stdout/stdin close causes; publish close cause before canceling active emit. |
| `applyUpdate`, `stepCancelLocked`, `sealStepLocked`, `stopForClose`, `runTurn`, `acquireTurn`, `startColdStep`, `finishStep`, `finishAttempt`, `close` | `P3:1660,1693,1736,1769,1780,1878,2025,2222,2322,2400` | Touch `step.signals` on accepted updates (before text-empty return) and handoffs; bind `w.lastAccountID`/`lastResponseID` in `acquireTurn`; publish concrete causes into `step.signals` before `cancelEmit` in overflow (`P3:1676`/`1693`), `stopForClose` (`P3:1769`), `close` (`P3:2332`), idle watchdog (`runTurn`), `finishAttempt`, and `finishStep`; fold bridge/hint counts; add cold setup timeout and active-turn idle watchdog; reject active-caller `cancelled` before frozen-batch emission. |
| `mistralHistoryTagPattern`, `escapeMistralHistoryTags`, `buildMistralACPTurn` | `P4:68,312,359`, `U:mistral_acp.go:35,279,326` | Rewrite cold history tool calls to `<historical_tool_call>` using `group := acpToolGroup(turn.requestID)` and `acpWireToolNames(turn.tools, acpMaxMCPToolName-len(group)-1)` with `"tools." + group + "." + wireName`; escape new tags. |
| `mistralACPRuntime` | `P4:212`, `U:mistral_acp.go:179` | Resolve `anthropicNativeStreamInterval(s.cfg)` and `mistralACPKeepaliveInterval(s.cfg, idleInterval)` and pass into `newMistralACPManager`. |
| `forwardViaMistralACP`, `mistralSafeTurnError`, `ctxErrorOf` | `P4:787,1069,1080`, `U:mistral_acp.go:754,1036,1047` | Use `acpStreamWriter` with activity-gated keepalive ticker and cause-precedent close; remove `toolSeen = true` on `resumed`; log `response_id`, `bridge_activations`, `corrective_hints`; downgrade caller cancel log level; wrap causes via `mistralRedactedError` (retire flattening in `ctxErrorOf`). |
| `mistralCCResponseNormalizer.Read`, `flushFrame` | `P4:2071,2113`, `U:mistral_http.go:883,925` | Set `n.terminal = io.EOF` after copying complete `[DONE]` frame so next read returns `io.EOF` with zero extra upstream read. |

### 3.3 Kept Unchanged Symbols and Boundaries (Adjacent Contracts)

- `P1:317` / `U:mistral.go:43` (`HTTPUpstreamProfileDefault`), `P1:611` / `U:mistral.go:337` (shared redactor) — reused directly.
- `P3:28-29,58-90` (`errACPUpstreamTruncated`, `errACPEgressAborted`, `egressMux`, `authorizedWorker`, `serveModelCard`) — auth and egress routes stay intact.
- `P3:349-460,553-738` (MCP batching timers, `acpToolCall`, `acpWireToolNames`, `mistralCanonicalJSON`, `serveMCP`, `acpMCPSingleCallRejected`) — MCP wire & single-call admission stay unchanged.
- `P3:775-798,1387,2367-2374,2428,2465` (worker state machine, `resumeMatches`, `beginEgress`, 3/6 `admitAttempt` cap, permission callback, `observeACPChunk`) — kept unchanged; `observeACPChunk` still observes original upstream bytes.
- `P4:113-201,640,724-751,1003,1089,1893-2063,2247-2423,2507` (`mistralRequestState`, `mistralACPConfigHash`, `mistralACPBody`, `mistralACPErrorResponse`, `finalizeMistralForward`, `sendMistralCCUpstreamRequest`, `mistralChatResponsesBody`, `OpenAIGatewayService.mistral`) — unchanged contracts.
- `U:openai_gateway_anthropic_native_pump.go:170` (`anthropicNativeStreamInterval`) and `U:openai_gateway_service.go:475` (`OpenAIGatewayService.cfg`) — reused directly without adding duplicate getters or new service fields.

### 3.4 Removed / Retired Behaviors

- `resumed` branch setting `toolSeen = true` (`P4:861`): removed so resumed `tool_choice=required`/forced requests validate per-request.
- `search_tool_functions` pass-through in `filterMistralEgressTools` (`P3:138`): removed so only `run_typescript` is advertised when caller tools exist.
- Literal `<tool_calls>` cold-history emission (`P4:527`): replaced with `<historical_tool_call>` referencing active session MCP names.
- Flattening `ctxErrorOf` / string-only `mistralSafeTurnError` (`P4:1069,1080`): replaced by `mistralRedactedError` wrapping.

## 4. Freeze-Ready Contract and Verification Plan

1. **C-01 (`messages[0]` Invariant)**: Egress MUST NOT modify `messages[0]` on any request.
2. **C-02 (Cold History & Native Catalog)**: Cold history MUST NOT emit literal `<tool_calls>` JSON arrays; prior calls MUST compute `group := acpToolGroup(turn.requestID)` (`P3:455,509`, already containing `"mcp_"`) and `acpWireToolNames(turn.tools, acpMaxMCPToolName-len(group)-1)` (exact `P3:514` 39-char UUID limit and caller-to-wire direction) and reference `"tools." + group + "." + wireName` (or mark unavailable if absent from current tools). `<sub2api_tool_catalog>` MUST explicitly forbid native `bash`/`read_file`/`write_file`/`edit`, `tools.file_system.*`, `tools.self.*`, and `tools.client.*`.
3. **C-03 (Egress Tools Filter)**: When caller tools exist, `filterMistralEgressTools` MUST advertise only `run_typescript`; when caller tools are absent, it MUST remove `tools` and `tool_choice`.
4. **C-04 (Streaming Response Bridge)**: `serveChat` MUST run `observeACPChunk` on original unsplit upstream bytes first, forward `reasoning_content`/`content` (including mixed text+tool chunks split in source order without duplication) and native `run_typescript`/`search_tool_functions` immediately, keep incomplete declared-name prefixes undecided until name assembly resolves, and synthesize `async function main()` (single or `Promise.all` via `"tools.mcp_" + sess.mcpAlias + "." + wireName`, where `sess.mcpAlias` is the bare `sub2api_<12-hex>` server alias from `P3:512`) ONLY upon receiving an actual complete `data: [DONE]` marker with complete valid JSON object arguments, preserving `id`, `model`, `created`, `finish_reason: "tool_calls"`, `usage`, and `[DONE]`. Missing-marker EOF MUST NEVER synthesize a bridged call or `[DONE]` (preserving `errACPUpstreamTruncated`). Truncated/length-stopped calls and multi-call batches under `parallel_tool_calls=false` MUST flush held tool frames verbatim without dropping calls or duplicating text.
5. **C-05 (Correlated Round-2 Corrective Warning)**: Egress MUST inspect only the trailing `role: "tool"` group matched by `tool_call_id` + `name` to the immediately preceding assistant message, trigger at most once per `tool_call_id` per step across the three defined structured error classes (supporting `Calls, in order:` suffixes via streaming JSON decode), append the note only to the matched tool result, and never trigger on ordinary caller output containing error strings.
6. **C-06 (Activity-Driven Keepalive & Turn Signals)**: Real activity timestamps and first-write-wins failure causes MUST flow lock-free from runtime to `acpStreamWriter` via `acpTurnSignals` (`turn.signals`) without holding `m.mu` during I/O. Keepalive comments (`: keepalive\n\n`) MUST be serialized through `acpStreamWriter.writeFrame`, start ONLY after first semantic streaming output, run at `min(configuredKeepalive, idleInterval/2)` (disabled when keepalive is `0`), fire ONLY while `signals.lastActivityTime()` is within `idleInterval` (when `> 0`), NEVER refresh `signals.lastActivity`, and stop/join cleanly before terminal writes or exit.
7. **C-07 (Reused Timeouts)**: `anthropicNativeStreamInterval(s.cfg)` MUST bound physical body read inactivity (refreshed only by that body's bytes), cold setup RPCs (`session/new` + config), and active-turn idle waiting across pre-output, required-tool withholding, and non-streaming `produce`. When configured interval is `0`, these idle/setup bounds MUST be disabled cleanly without zero-duration `WithTimeout`.
8. **C-08 (Worker, RPC, and Egress Cause Preservation)**: Stdout scanner errors, malformed JSON, invalid RPC IDs, stdin write errors, cross-platform child exit codes (Unix `*exec.ExitError` + Windows `acpExitCodeError`), non-200 egress body-read errors, bounded redacted `acpRPCError.Message`, and `mistralSafeTurnError` MUST preserve internal error chains (`errors.Is`/`errors.As`) while redacting sensitive values via `P1:611`.
9. **C-09 (Pipe-Close Precedence & Log Correlation)**: EVERY cancellation producer (queue overflow `P3:1676`/`1693`, `stopForClose` `P3:1769`, worker/manager close `P3:1308`/`2332`, idle watchdog `runTurn`, `finishAttempt`, and `finishStep`) MUST publish its concrete cause via `step.signals.recordCause(err)` BEFORE invoking `cancelEmit`, so concrete causes win over `errMistralStreamInterrupted` (with `abort` closing `pw` via `closeOnce` without waiting on `writeMu`). Turn failure/completion logs MUST record `response_id` (`turn.requestID`), physical `request_id`, `bridge_activations`, and `corrective_hints`; worker unexpected-exit logs MUST record `worker_id`, cross-platform `exit_code`, redacted `exit_error`, redacted stderr tail, and active/last account/response context. Caller `context.Canceled` MUST NOT log at `warn`.
10. **C-10 (Unsolicited `cancelled` Stop Reason)**: `stopReason == "cancelled"` MUST be evaluated before frozen-batch emission; if caller context is active, the turn MUST fail with `errACPPromptCancelled` instead of emitting `finish_reason: "stop"` or `[DONE]`.
11. **C-11 (Resumed Required Tool Choice)**: Resumed ACP steps with `tool_choice="required"` or forced tool MUST require a new tool call in the current request and fail with `errMistralRequiredToolMissing` (without flushing withheld text) when absent; `auto` resumes MUST keep immediate streaming.
12. **C-12 (Direct HTTP `[DONE]` Settlement)**: `mistralCCResponseNormalizer` MUST copy complete `data: [DONE]` frames into `pending`, set `terminal = io.EOF`, drain `pending` across small buffers, and return `io.EOF` with zero subsequent upstream reads, while preserving `errors.Is` on pre-marker cancellation and pre-marker usage.
13. **C-13 (Patch & Build Discipline)**: Edits MUST touch only `plugins/sub2api-mistral-provider/patches/0002..0004` (`-U3` LF unified diffs, `gofmt -w`) and flat `tests/test_mistral_acp_runtime_test.go` + `tests/test_mistral_service_test.go`. Do NOT put tests inside patches or run raw `go test` in the unpatched repo; verify exclusively through `python3 scripts/build.py` (including Windows cross-compile / `Add-on B` audit of `mistral_acp_proc_windows.go`).
14. **C-14 (Observable Acceptance Verification)**: Every requirement R1–R4 MUST be verified at real boundaries using reused fake-agent and upstream stub harnesses (no source-regex tests, no prompt/log prose assertions per `.trellis/spec/engineering/testing.md`).

## 5. Rollout and Rollback

- Rollout: regenerate `0002`, `0003`, `0004` patches cleanly against upstream `v0.2.32`, run `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 scripts/build.py` (combined build + tests) and `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 plugins/sub2api-mistral-provider/scripts/build.py` (standalone Mistral build + tests, verifying Windows cross-compile of `mistral_acp_proc_windows.go` alongside native `darwin-arm64` runtime tests), and audit diffs against `C-01`–`C-14`.
- Rollback: self-contained patch rollback in `plugins/sub2api-mistral-provider` (`P2`/`P3`/`P4` + 2 Go test files); zero SQL migrations, zero persisted schema changes, zero `accounts.extra` format changes.
