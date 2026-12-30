# Research: Mistral Vibe ACP Codebase Concurrency Audit

- **Query**: When does a Mistral request exhaust local ACP capacity, and how do runtime lifecycles and tests behave?
- **Scope**: Stage 1 source audit of `plugins/sub2api-mistral-provider/patches/`, upstream `Wei-Shaw/sub2api` `v0.2.32` callers, the five flat test suites, and active specs
- **Date**: 2026-12-28

## 1. Patch Map and Capacity Failure Path

Go paths below are relative to `backend/internal/` unless prefixed with `backend/cmd/`. Bare Go filenames refer to `backend/internal/service/`.

| Patch | Owned Files and Responsibility |
|---|---|
| `0001-platform-catalog.patch:29-34,161-171,274-709,795-813` | `domain/platforms.go`, `account.go`, `mistral.go`, `provider_profile.go`: platform routing, connection identity, and wallet selection |
| `0002-runtime-install.patch:6,1156,1226,1421-1455` | `mistral_acp_install.go`, `mistral_acp_proc_unix.go`, `mistral_acp_proc_windows.go`, admin install/status routes |
| `0003-runtime-session.patch:6,1130,1549` | `mistral_acp_egress.go` (`+1118`), `mistral_acp_mcp.go` (`+413`), `mistral_acp_runtime.go` (`+2133`): loopback server, MCP bridge, and ACP worker pool |
| `0004-gateway-forwarding.patch:5-33,1412,2657-2839` | `mistral_acp.go` (`+1373`), `mistral_http.go`, HTTP/WebSocket callers, account tests, and gateway shutdown hook |
| `0005-quota-account-policy.patch:204-272,581-709,1375,1770-1837` | Scheduler metadata projection, policy validation, and wallet rate limits |
| `0006-admin-ui.patch:85-114,332-349,503-539,548-704` | Vue account forms for ACP install status and `allow_api_fallback` |

### Exact `errACPBusy` Call Chain

1. `errACPBusy` (`0003-runtime-session.patch:1590`, `mistral_acp_runtime.go:41`) defines `"vibe-acp capacity is busy"`.
2. `acquireTurn` (`0003-runtime-session.patch:1583,3022-3024,3103-3115`, `mistral_acp_runtime.go:34,1473-1475,1554-1566`) starts one `15s` timer (`acpAcquireTimeout`) and returns `errACPBusy` only when that timer expires while waiting on `m.availCh`.
3. `runTurn` (`0003-runtime-session.patch:2845-2861`, `mistral_acp_runtime.go:1296-1312`) cancels step contexts and returns `errACPBusy` without releasing a worker.
4. `forwardViaMistralACP` (`0004-gateway-forwarding.patch:965-1008,1113-1145,1187-1217`, `mistral_acp.go:932-975,1080-1112,1154-1184`) preserves `errACPBusy` through `mistralSafeTurnError` (`mistral_acp.go:1253-1276`) and passes pre-output failures to `mistralACPErrorResponse`.
5. `mistralACPErrorResponse` (`0004-gateway-forwarding.patch:1221,1229-1235`, `mistral_acp.go:1188,1196-1202`) returns `*UpstreamFailoverError` (`StatusCode: 529`, `Stage: GatewayFailureStageRequestCompatibility`, `Reason: "mistral_acp_busy"`, `NextAccountAction: NextAccountStop`, `RequestScopedTransient: true`, `ClientStatusCode: 503`, `ClientMessage: "Mistral Vibe ACP runtime capacity is busy, please retry later."`).
6. `sendMistralCCUpstreamRequest` (`0004-gateway-forwarding.patch:2117,2151-2169`, `mistral_http.go:705,739-757`) returns the Go error before the HTTP 402 `2304` PayG fallback check (`lines 757-789`).
7. Gateway handlers return HTTP `503` (or SSE error / `response.failed` if an earlier Redis slot-wait ping already committed HTTP `200` at `handler/gateway_helper.go:447-495`, or WebSocket `1013` `StatusTryAgainLater` at `handler/openai_gateway_handler.go:4828-4866`). Admin connection tests send an SSE error event (`mistral_acp.go:1340-1362`), and `codex-candy-eval` maps the raw error via `response.ErrorFrom` (`plugins/codex-candy-eval/patches/0004-admin-channel.patch:428-446`).

## 2. Worker Pool State Machine, Synchronization, and Timers

- **Lazy Initialization**: `mistralACPRuntime` (`mistral_acp.go:187-252`) starts one initializer goroutine on first turn. `newMistralACPManager` (`mistral_acp_runtime.go:408-475`) reads `sysutil.MemoryLimitBytes()` (`pkg/sysutil/memory.go:18-28`), sets `capacity = min(4, max(1, int(memoryLimitBytes/(1<<30))))`, removes stale `.worker-*` directories (`lines 439-450`), binds loopback `http.Server` on `127.0.0.1:0` (`ReadHeaderTimeout: 10s`, `IdleTimeout: 30s`, `MaxHeaderBytes: 64 KiB`, `lines 451-457`), and pre-starts one idle worker.
- **Counted States**: `acquireTurn` (`mistral_acp_runtime.go:1470-1608`) counts every worker except `acpWorkerRetiring` (`Starting`, `Idle`, `Active`, `Parked`, `Cleaning`). It prefers an exact parked resume (`lines 859-874, 1493-1515`), then an idle worker (`lines 1516-1528`), then spawning when `live < m.capacity` (`lines 1529-1542`, linked to caller `ctx` and manager shutdown), then synchronous eviction of the oldest parked worker (`lines 1543-1553`), and finally waiting on `m.availCh` (`lines 1554-1566`).
- **Stream Hold and Cleanup Hold**: `forwardViaMistralACP` writes deltas synchronously to an `io.Pipe`, holding the worker active until `runTurn` exits (`mistral_acp.go:998-1024, 1080-1089`). `finishStep` (`mistral_acp_runtime.go:1842-1897`) drains physical attempts (`acpDrainTimeout = 2s`), parks successful tool turns for `30s` (`acpParkTTL`), or spawns `go m.runCleanup(worker, old)` (`10s` cleanup deadline, `lines 1759-1840, 1911-1946`) while keeping the worker unavailable in `acpWorkerCleaning`.
- **Mutex and I/O Audit**: `rt.mu`, `m.mu`, and `acpInstallMu` release before disk I/O, process spawn, RPC waits, and upstream HTTP calls (`mistral_acp.go:199-251`, `mistral_acp_runtime.go:458-529, 961-985, 1524-1552, 1612-1628, 1805-1825`, `mistral_acp_egress.go:90-103, 758-770, 844-865`, `mistral_acp_mcp.go:315-346, 375-409`). Per-stream `writeMu` spans pipe writes for one response (`mistral_acp.go:831-930`), and per-child `stateMu`/`jobMu` guard termination calls (`mistral_acp_proc_unix.go:31-62`, `mistral_acp_proc_windows.go:160-190`).
- **Synchronization Objects**:
  - `mistralACPManager` (`mistral_acp_runtime.go:206-224`): `closeCtx`, `runCtx`, `mu`, `workers []*acpWorker`, `wg sync.WaitGroup`, `closeOnce`, `availCh`, `closedDone`, `server *http.Server`, `upstream HTTPUpstream`.
  - `acpWorker` (`lines 279-303`): single `session *acpSession`, `ctx`/`cancel`, `stdin`, `done`, `1024`-entry `write chan acpWrite`, `pending map[uint64]*acpRPCResult`, `models map[string]acpModelCard`, `lease uint64`, `parkTimer`, `activePromptID`, `activeAgentID`.
  - `acpSession` (`lines 342-386`): `prompt *acpRPCResult`, `events []acpUpdate`, `bytes int` (`8 MiB` cap), `usage`, tool maps, `notify chan struct{}`, `abortCh`.
  - `acpStep` (`lines 152-204, 2000-2057`): caller/upstream/emit cancel funcs, cumulative physical attempt cap (`3`, or `6` with MCP tools), `inFlight`, `drainDone`.

## 3. Child Process Lifecycle and Shutdown Join

- **OS Process Control**:
  - Unix (`!windows`, `mistral_acp_proc_unix.go:1-64`): `Setpgid: true` process group, `SIGKILL` to `-pgid`, and up to 50 non-blocking `Wait4` reaps.
  - Windows (`mistral_acp_proc_windows.go:1-190`): suspended start (`CREATE_SUSPENDED`), kill-on-close Job Object assignment, thread resume, and guarded job/process handle closure.
  - Untouched baseline note in `0002-runtime-install.patch:567-638, 714-770`: `mistral_acp_install.go` renames staged install directories before the `--version` smoke probe and deletes on failure.
- **Worker Goroutines (`launchWorker`, `mistral_acp_runtime.go:639-766`)**: Starts 5 goroutines per worker: `stderr` copier, `stdout` scanner, process `wait`, exit coordinator (joins `stdout`, `stderr`, and `wait` before closing `w.done`), and `stdin` writer (`lines 696-717`, exits on `w.ctx.Done()` or write error without a separate `w.done` join).
- **Gateway Shutdown (`CloseOpenAIWSPool` -> `closeMistralRuntime` -> `mgr.Close`, `mistral_acp.go:254-279`, `mistral_acp_runtime.go:1948-1990`)**:
  - `wire_gen.go:588-603, 910-975` calls `CloseOpenAIWSPool` before closing Redis and Ent.
  - `closeMistralRuntime` passes a `10s` deadline to `mgr.Close(ctx)`.
  - `mgr.Close` sets `closeCtx` under `closeOnce`, marks closing, wakes `availCh` waiters, cancels active steps, cleans parked/idle workers outside `m.mu`, and waits on `m.wg` (`closedDone`).
  - **Shutdown Gap (`mistral_acp_runtime.go:1982-1990`)**: If `ctx.Done()` (`10s`) fires before `closedDone` (for example, when a hung child stalls `cleanupSession`), `mgr.Close` calls `m.cancelRun()` and returns `ctx.Err()` immediately without waiting for `closedDone` or `w.done` process reaping.

## 4. Five Flat Suites and Active-Spec Test Audit

`scripts/build.py:298-321` and `tests/support.py:8-73` run Vitest and grouped Go package tests across the five flat suites under `plugins/sub2api-mistral-provider/tests/`:

1. `test_account_repo_mistral_quota_test.go:52-294`: Repository metadata projection, stale snapshot rejection, row-locked JSONB merges. Zero ACP pool calls.
2. `test_mistral_account_ui.test.ts:169-659`: Vue `allow_api_fallback` payload and ACP install status polling. Zero ACP turn concurrency checks.
3. `test_mistral_handler_test.go:25-166`: Admin model filtering and ACP install status endpoints.
4. `test_mistral_service_test.go:291-1494`: Wallet fallback, rate limits, WebSocket response IDs, stream closure, keepalives, and 4-worker quota prober barrier (not ACP turns).
5. `test_mistral_acp_runtime_test.go:48-2912`: Fake child runtime tests covering sequential reuse, tool park/resume, install coordination, cancellation, timeouts, malformed frames, `8 MiB` overflow, and shutdown during one blocked stream.

### Verification Gaps and Legacy Test Flags

- **Missing Concurrency Coverage**: Zero tests saturate ACP worker or session capacity with concurrent turns, test `>= 10` concurrent turns on one account/worker, verify FIFO waiter ordering, verify waiter cancellation during queue wait, verify active-slot availability while sessions sit parked, or verify sibling session survival when one session on a shared worker fails or times out.
- **Flagged Pre-Existing Spec-Violating Legacy Assertions (`.trellis/spec/engineering/testing.md:19-39`)**:
  - Untouched suites: `test_mistral_account_ui.test.ts:285-395, 555-563, 987-996` matches UI error labels; `test_account_repo_mistral_quota_test.go:169-203` matches SQL fragments and debug log regexes; `test_mistral_handler_test.go:26, 102` and `test_mistral_service_test.go:171, 1159-1168, 1450` match monitor strings and mutate global Gin mode without restore.
  - Touched suite `test_mistral_acp_runtime_test.go` untouched baseline lines: `1370-1382, 2505-2518` match formatted error substrings; `1953-1979, 2242-2254` match prompt hint templates and production helper outputs; `1904-1910` mutates global logger sink without restore. Zero production-source scans or test-only production hooks exist.
