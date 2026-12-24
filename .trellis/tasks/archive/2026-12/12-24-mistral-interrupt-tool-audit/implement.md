# Implementation Plan: Mistral Plugin ACP Consistency, Liveness, and Diagnostics

## Execution Order

Work exclusively in an isolated temporary Sub2API `v0.2.32` patched tree (never run manual `go test` in the raw workspace), format modified Go files with `gofmt -w`, regenerate `-U3` LF patches (`0002-runtime-install.patch`, `0003-runtime-session.patch`, `0004-gateway-forwarding.patch`), update the two flat Go test suites, and verify through `python3 scripts/build.py`.

### Step 1: Cross-Platform Process Exit Boundary (`P2`)
- Edit `backend/internal/service/mistral_acp_proc_windows.go` (`P2:1401`) to add unexported `type acpExitCodeError uint32` (`Error() string`, `ExitCode() int`) and return it on nonzero child exit codes so both Unix (`*exec.ExitError`) and Windows satisfy `interface{ ExitCode() int }`.
- Keep `mistral_acp_proc_unix.go` unchanged (`cmd.Wait()` already returns `*exec.ExitError`).

### Step 2: Runtime Session, Egress, and MCP Updates (`P3`)
1. **`mistral_acp_mcp.go` (`P3:504`)**:
   - Strengthen `<sub2api_tool_catalog>` wording in `initMCPState` to explicitly forbid built-in `bash`/`read_file`/`write_file`/`edit`, `tools.file_system.*`, `tools.self.*`, and `tools.client.*` and require `run_typescript` with `"tools." + group + ".<tool_name>(args)"` (i.e. `tools.mcp_sub2api_<12-hex>.*`).
   - Keep `acpWireToolNames` and `sess.mcpTools` / `sess.mcpAlias` authoritative for bridge and cold-history name resolution.
2. **`mistral_acp_runtime.go` (`P3:775–2465`)**:
   - Add `acpTurnSignals` (`lastActivity atomic.Int64`, `firstCause atomic.Pointer[error]` with nil-safe `touch`/`lastActivityTime`/`recordCause`/`cause` methods) and attach pointer field `signals *acpTurnSignals` on `acpTurn` (`P3:815`, nil during value copies) and `acpStep` (`P3:1021`).
   - Add sentinels `errACPIdleTimeout`, `errACPUpstreamIdleTimeout`, `errACPPromptCancelled`.
   - Extend `mistralACPManager` & `newMistralACPManager` (`P3:865,1036`) to accept/store `idleTimeout`, `keepaliveInterval`, and `nextWorkerID`.
   - Extend `acpTurnResult` (`P3:848`) with `bridgeActivations`, `correctiveHints`; extend `acpWorker` (`P3:929`) with `id`, `closeErr`, `lastAccountID`, `lastResponseID`; extend `acpStep` (`P3:1021`) with `signals`, `bridgeActivations`, `correctiveHints`, `hintedToolCallIDs`, `callerCtx`.
   - Update `acpRPCError.Error()` (`P3:897`) to include bounded redacted `Message`.
   - Update `launchWorker`, `closeTransport`, `send`, and `read` (`P3:1246,1308,1424,1540`) to check `scanner.Err()`, wrap distinct stdout/stdin/JSON/RPC-ID close causes once, capture cross-platform `exit_code` via `interface{ ExitCode() int }` plus redacted `exit_error` (`waitErr.Error()`, keeping `mistral_acp_runtime.go` free of Unix-only `syscall.WaitStatus`), and log `worker_id`, `exit_code`, redacted `exit_error`, redacted stderr tail, and active/last account/response context (bound in `acquireTurn` under `m.mu`).
   - Update `applyUpdate` (`P3:1660`), `stepCancelLocked` (`P3:1693`), `stopForClose` (`P3:1769`), and `close` (`P3:2322`) to refresh `step.signals.touch` on accepted current-session updates before the text-empty early return, and publish `sess.overflowErr` / close cause into `step.signals.recordCause` BEFORE invoking `cancelEmit`.
   - Update `startColdStep` (`P3:2025`) to bound `session/new` + config RPCs with `idleTimeout` when `> 0`.
   - Update `runTurn` (`P3:1780`) to enforce `step.signals.lastActivityTime()` idle timeout when `idleTimeout > 0` across pre-output, withheld, active, and non-streaming turns (publishing `errACPIdleTimeout` into `step.signals` before `cancelUpstream`/`cancelEmit`), and check `stopReason == "cancelled"` BEFORE frozen-batch emission (`P3:1826,1848,1873`, failing active-caller turns with `errACPPromptCancelled`).
   - Update `finishStep` (`P3:2222`), `sealStepLocked` (`P3:1736`), and `finishAttempt` (`P3:2400`) to fold bridge/hint counts and publish concrete failure into `step.signals` before `cancelEmit`.
3. **`mistral_acp_egress.go` (`P3:116–320`)**:
   - Update `filterMistralEgressTools` (`P3:116`) to keep ONLY `run_typescript` when `callerHasTools` (removing `search_tool_functions`) while leaving `messages[0]` untouched.
   - Add `applyEgressCorrectiveHints` in `serveChat` covering the three defined structured error classes (`InvalidToolCall`/`tool_denied`, nested `ToolError` `tool_denied`/`permission_denied` on `tools.file_system.*`/`tools.self.*` with `json.NewDecoder` supporting `Calls, in order:`, and nested `TypeError` with `tools.client.*` in matched assistant code), handling both string and array-part `role: "tool"` contents and synchronizing `step.hintedToolCallIDs`/`step.correctiveHints` under `m.mu`.
   - Add per-attempt physical body read idle timer (armed after headers when `idleTimeout > 0`, refreshed only by that body's bytes), touch `step.signals` on non-zero reads, preserve non-200 status + body-read error (`P3:257`), and preserve first physical failure classified against `step.callerCtx` (`P3:189`).
   - Add `acpEgressBridge` + `acpBridgedCall` (`newACPEgressBridge`, `feedChunk`, `finalize`) in `serveChat` running AFTER `observeACPChunk` on SSE responses: immediate relay for reasoning/content (splitting mixed text+tool chunks once in source order without duplication on fallback) and native `run_typescript`/`search_tool_functions`, prefix-aware handling of fragmented declared tool names, candidate buffering only for exact declared caller tool names with valid JSON object arguments, deterministic index-ordered `async function main()` single/`Promise.all` rewrite (`"tools.mcp_" + sess.mcpAlias + "." + wire`, where `sess.mcpAlias` is the bare `sub2api_<12-hex>` server alias from `P3:512`) triggered ONLY upon complete `data: [DONE]` (never on missing-marker EOF, preserving `errACPUpstreamTruncated` at `P3:314`), preserving `id`/`model`/`created`/`finish_reason: "tool_calls"`/usage/`[DONE]`, explicit fallback flushing held tool frames verbatim for `parallel_tool_calls=false` multi-call or truncated/length-stopped calls, updating `step.bridgeActivations` under `m.mu`.

### Step 3: Gateway Forwarding, Stream Writer, and Direct HTTP `[DONE]` (`P4`)
1. **`mistral_acp.go` (`P4:68–1085`)**:
   - Rewrite cold-history assistant tool call serialization (`P4:527`) to `<historical_tool_call>` using `group := acpToolGroup(turn.requestID)` (complete `"mcp_sub2api_<12-hex>"` group from `P3:455,509`) and `acpWireToolNames(turn.tools, acpMaxMCPToolName-len(group)-1)` (exact `P3:514` 39-char UUID limit and caller-to-wire direction) referencing `"tools." + group + "." + wireName`, and update `mistralHistoryTagPattern` / `escapeMistralHistoryTags` (`P4:68,312`).
   - Pass `anthropicNativeStreamInterval(s.cfg)` and `mistralACPKeepaliveInterval(s.cfg, idleInterval)` into `newMistralACPManager` from `mistralACPRuntime` (`P4:231`).
   - Attach `signals := &acpTurnSignals{}` to `turn.signals` in `forwardViaMistralACP` (`P4:787`) and introduce deadlock-free `acpStreamWriter` receiving `signals`, separating complete-frame `writeMu` serialization from non-blocking `closeOnce` `abort` (`pw.CloseWithError`), owning the activity-gated `: keepalive\n\n` ticker (started once via `markStarted` after first semantic chunk, joined via `waitKeepalive` before success terminal writes and in `produce` defer) and cause-precedent terminal pipe closure (caller `turnCtx.Err()` -> `signals.cause()` -> `errMistralStreamInterrupted`).
   - Remove `toolSeen = true` in the `resumed` branch (`P4:861`).
   - Update turn failure/completion logs (`P4:919,931`) to include `response_id` (`turn.requestID`), `bridge_activations`, and `corrective_hints`, and log caller `context.Canceled` at `debug`.
   - Replace string-flattening in `mistralSafeTurnError` / `ctxErrorOf` (`P4:1069,1080`) with `mistralRedactedError` (`Error()` redacted, `Unwrap()` original cause).
2. **`mistral_http.go` (`P4:2071–2125`)**:
   - In `mistralCCResponseNormalizer.flushFrame` (`P4:2120`), set `n.terminal = io.EOF` after copying a complete `data: [DONE]` frame into `n.pending` so `Read` drains `pending` then returns `io.EOF` with zero additional upstream read while preserving pre-marker cancellation `errors.Is`.

### Step 4: Flat Go Test Additions (No Tests Inside Patches)
1. **`plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go`**:
   - Reuse existing `TestMistralACPFakeAgent`, `TestMistralACPEgressFailures`, `TestMistralACPMCPBatchAndResume`, and barrier/channel helpers; extend fake modes instead of creating a second harness.
   - Add targeted tests for: cold-history rewrite & escaping (including >39-char long caller names and collisions verified for exact complete-route equality `"tools." + group + "." + wireName` — including the single `mcp_` connector prefix — against the registered catalog route), `tools[]` filtering (`search_tool_functions` removed, `messages[0]` byte-identical), streaming bridge (immediate thinking relay, immediate mixed text+tool relay without duplicate text on fallback, fragmented declared-name prefixes & non-matching prefixes, single & `Promise.all`, `parallel_tool_calls=false`, preserved `id`/`model`/`created`, complete args followed by missing-`[DONE]` EOF failing with `errACPUpstreamTruncated` and zero synthetic `[DONE]`, length-stop safety, original usage accounting), Round-2 correlated warnings (all 3 error classes, `Calls, in order:` suffix, string & array `content`, dedup, zero false triggers on ordinary caller output), activity-driven keepalive & timer isolation, cold setup / physical read / pre-output / withheld / non-stream idle timeouts + `0` disable, typed worker/scanner/stdin-write/exit-code/non-200-read/RPC-message causes & `errors.Is`/`errors.As`, pipe-close race precedence under blocked incremental pipe reads (including queue overflow and shutdown producers), turn log correlation fields & caller-cancel level, unsolicited `cancelled` stop (including frozen-batch ordering), and resumed `tool_choice=required` vs `auto`.
2. **`plugins/sub2api-mistral-provider/tests/test_mistral_service_test.go`**:
   - Add direct HTTP `mistralCCResponseNormalizer` `[DONE]` immediate-EOF test on a still-open socket (small buffers, zero extra read, once-only close, preserved pre-marker cancellation `errors.Is` and usage).
   - Add downstream consumer keepalive-comment safety checks (Raw Chat, `scanCCStream` Responses/Messages, WebSocket bridge).

## Validation Commands and Review Gates

- Patch regeneration & formatting check: `gofmt -w` on all changed Go files, `-U3` LF unified diffs, `git diff --check`.
- Primary project build & test entrypoints (replace all manual `go build`/`go vet`/`go test` per `.trellis/spec/plugins/delivery-and-patches.md`; `scripts/build.py:162` splits `SUB2API_BUILD_PLATFORMS` on whitespace):
  - Combined build + tests: `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 scripts/build.py`
  - Standalone Mistral build + tests: `SUB2API_BUILD_PLATFORMS='darwin-arm64 windows-amd64' python3 plugins/sub2api-mistral-provider/scripts/build.py`
  - Scope note (`Add-on B`): `windows-amd64` verifies Go cross-compilation and source audit of `mistral_acp_proc_windows.go`, while native fake-agent subprocess tests execute on `darwin-arm64` (`test_mistral_acp_runtime_test.go:49` skips the shell-based fake on Windows).
- Review gates:
  - **Gate 1** (Stage 1): Independent read-only external `codex` (`gpt-6.1-sol`, `xhigh`) review against `delivery-checklist.md`.
  - **Gate 2** (Stage 2): Independent read-only `trellis-check` (or assigned reviewer) after edits join.
  - **Gate 3** (Stage 3): Fresh zero-context full-scope audit + `get_context.py --mode packages` before commit/archive.

## Risky Files and Rollback Points

- High-concurrency / lifecycle sensitive files: `mistral_acp_runtime.go` (locks, worker state, pipe/emit cancel ordering), `mistral_acp_egress.go` (streaming bridge + body idle timer + `observeACPChunk` ordering), `mistral_acp.go` (`acpStreamWriter` keepalive & pipe close), `mistral_acp_proc_windows.go` (uncompiled locally without `windows-amd64` cross-build).
- Rollback point: clean `git checkout -- plugins/sub2api-mistral-provider/patches plugins/sub2api-mistral-provider/tests` restores baseline cleanly with zero schema or runtime state migration.
