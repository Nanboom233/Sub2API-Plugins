# Implementation Plan: Mistral Vibe ACP Runtime Concurrency Optimization

## 1. Execution Scope and Workspace Safety

- Touch only `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`, `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` (restricted strictly to the five proven redundancy regions in `mistral_acp.go`, leaving `mistral_http.go` and every other hunk unchanged), and `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go` (preserving `// sub2api-package: backend/internal/service` and `//go:build unit` on lines `1-4`).
- Stage upstream `Wei-Shaw/sub2api` at `v0.2.33` in an isolated `/tmp` directory, apply `plugins/sub2api-mistral-provider/patches/0001` through `0006` (`git apply --binary`), edit the three `0003` Go files and `mistral_acp.go` in `0004`, inspect the reapplied source directly per `.trellis/spec/guides/tool-use.md:23-26`, run `gofmt -w` on all four staged Go files and `test_mistral_acp_runtime_test.go`, export `0003-runtime-session.patch` and `0004-gateway-forwarding.patch` preserving all existing hunks, and verify `0001..0006` apply cleanly in `/tmp` before writing the patches back to the repository.
- Never run `git checkout --` or reset commands in the repository or submodules, and never run manual `go test`, `go vet`, or `go build`. Run all build and grouped flat-suite checks exclusively through `UPSTREAM_TAG=v0.2.33 python3 scripts/build.py`.
- Follow the frozen contract in `design.md` Sections 4 and 5 (incorporating the unified Gate 1 Round 2 de-redundancy delta). Stop and report immediately if any caller contract diverges from `design.md`.

## 2. Ordered Implementation Checklist

1. **Startup Ownership, `48 + 48` Capacity, `R:2216-2245` Exit Cause Selection, and Retirement (`mistral_acp_runtime.go`)**:
   - Configure `maxWorkers` (`1..8`), `acpMaxActiveSessionsPerWorker = 48`, `acpMaxParkedSessionsPerWorker = 48`, `acpScaleOutActiveThreshold = 8`, `acpCachedProfileRetention = 16`, `acpAcquireTimeout = 60 * time.Second`, `acpColdHoldGrace = 10 * time.Second`, `acpCloseReapTimeout = 3 * time.Second`, `errACPCloseReapTimeout`, `w.write` capacity `2048`, `1`-buffered `w.coldGate`, `w.drainCh`, and `24`-char `w.mcpPlaceholder` via `acpRandomHex(8)` (`R:2162`).
   - Keep `acpWorkerStarting` under exclusive startup ownership, use `acpWorkerRetiring` as sole removal claim, use `w.coldOwner *acpSession` as sole cold-gate record, derive tool availability from `len(sess.mcpTools) > 0`, and derive prompt completion from existing `sess.promptClosed()` with pre-send `sess.promptSent` (zero duplicate booleans).
   - In `launchWorker`, preserve `R:2216-2245` exit-cause selection (immediate reader error, `500ms` exit-status wait on clean EOF, reader drain when `waitDone` arrives first, preserved writer `EPIPE`, and unexpected-exit fields per `T:2520-2610`), call `w.closeTransport(m, cause)` **before** closing `w.done`, cancel `w.cancel()`, join `stdout`, `stderr`, `wait`, and `<-w.writerDone`, and close `w.done`.

2. **Unopened Gate Reservation Inside `acquireTurn`, Ordinary Queue Entry, and `initializingCold`-Protected Turnover (`mistral_acp_runtime.go`)**:
   - Keep unchanged `acquireTurn(ctx, step)` signature: acquire `sess.initMCPState(step.turn, best.mcpPlaceholder)` and `<-best.coldGate` (`best.coldOwner = sess`, rechecking `ctx`, `best.ctx`, closing, and drain) **inside `acquireTurn`'s single `60s` timer loop while `best.initializingCold > 0`** before attaching `sess.step` or publishing `best.sessionsByMCP`, requeuing transparently at the cold head on `best` drain/loss without contaminating `step` contexts or `finishStep`.
   - Enqueue ordinary unmatched cold callers once at the tail of `m.waiters` (`1`-buffered `chan struct{}` + first-cause `terminalErr`), have `wakeWaitersLocked` allocate `free[w] = 48 - w.activeSlots` to `w`'s pins first and then FIFO cold waiters, verify `w.compatibleCard` on parked resumes, check `maybeScaleOutLocked` (`activeSlots >= 8`) on cold and resumed claims, and trigger destructive `ensureCompatibleCapacityLocked` turnover **only** for the actual `firstColdWaiterLocked()` on conflicting workers with `initializingCold == 0`.

3. **Live-Exempt `16`-Entry Profile Cache and `24`-Char Templating (`mistral_acp_runtime.go`, `mistral_acp_mcp.go`, `mistral_acp_egress.go`)**:
   - Update `initMCPState(turn, catalogPlaceholder)` (`R:1305`) to compute wire tool truncation from `len(realGroup)` (`R:1322`) while templating the 3 `<sub2api_tool_catalog>` lines when `len(sess.mcpTools) > 0`.
   - Under committed `w.coldOwner == sess`, keep only file I/O outside `m.mu` while committing all `w.profiles` deletions and miss insertions (`refs = 1`) under `m.mu` (`16` unreferenced target, `refs > 0` live entries exempt until `tryFinalizeSessionLocked`), and release `w.coldOwner == sess` via `tryReleaseColdGateLocked` once `coldWirePending == 0` and first validated `serveChat` arrives (or `promptSent && promptClosed()` / `!promptSent && setupExited` / `w.closed`).
   - In `serveChat`, release `w.coldOwner == sess` on first validated chat and restore `"mcp_" + sess.mcpAlias` only inside `messages.0.content`'s `<sub2api_tool_catalog>` block via `sjson` in-place byte update (preserving exact `vibe-acp` JSON key order, headers, `tools`, `metadata`, and `Content-Length`) on every attempt when `len(sess.mcpTools) > 0`.

4. **Pending Registration, Pre-Ack Cancellation, Pinned Settlement, and Two-Condition Disposal (`mistral_acp_runtime.go`, `mistral_acp_egress.go`, `mistral_acp_mcp.go`)**:
   - Pass `sess` to both `set_config_option` calls at `R:3250-3255`; keep pre-send `sess.promptSent = true` at `R:3277-3288` (undone only on `!enqueued` at `R:3292-3305`, preserving `sess.prompt` identity); return `(id, res, enqueued, err)` from `startCall` using `installSession != nil` and `coldSess != nil` directly for `inFlightOpens`/`coldWirePending`; check `w.pending[id] == res && res.coldSess != nil` under `m.mu` on pre-ack/post-ack cancellation; transfer surviving-pool pinned waiters before pending prompt settlement in `closeTransport`; pair ordinary `scheduleCleanupLocked` (`w.cleaningCount++`, `m.wg.Add(1)`) with `runCleanup`/`tryFinalizeSessionLocked` without consuming the worker's lifetime `m.wg`; register orphan `cleaningCount++` + `m.wg.Add(1)` before `completePendingLocked` on `abortedOpen` late IDs; and finalize routes, profiles, and `cleaningCount--` in `tryFinalizeSessionLocked` on the later of `cleanupDone` and `coldWirePending == 0`.
   - Route `serveChat` via `w.sessionsByID[X-Affinity]`, pass `>= 48` / `2x` pool concurrency hint at `R:850`, bind synchronized `http.ResponseController.SetWriteDeadline` (`R:957`) to `step.upstreamCtx`, and route `serveMCP` via `w.sessionsByMCP[bearerToken]`.

5. **Single-Lock Sealing, `park bool` Check, and `mgr.close(ctx)` Reaping (`mistral_acp_runtime.go`)**:
   - In `finishStep`, after the `2s` `<-step.drainDone` barrier, hold **one** `m.mu` critical section across `sealStepLocked` (`R:2771`, combined with return/drain errors), `finishStep`'s existing `park bool` + `!s.promptClosed()` `shouldPark` (`R:3391, 3422-3439`), successor registration (parking with captured `leaseGen` OR `scheduleCleanupLocked`), `w.activeSlots--`, `tryReleaseColdGateLocked`, `maybeRetireWorkerLocked`, and `wakeWaitersLocked`.
   - In `mgr.close(ctx)`, leave `acpWorkerStarting` to startup owners, record `errACPManagerStopped` before canceling emitters, force-cancel `m.ctx` on `ctx.Done()`, wait up to `3s` on `<-m.closedDone`, and join `errACPCloseReapTimeout` if incomplete.

6. **Migrate `T:1949-1979` & `T:2744-2810`, Upgrade Fake Child, and Add Concurrency Tests (`tests/test_mistral_acp_runtime_test.go`)**:
   - Migrate `T:1949-1979` and `T:2744-2810`, retain `T:1768-1785` and `T:2520-2610`, synchronize fake child maps/IDs while reading selected profiles/MCP aliases and simulating `_host.py:1119` overlap, capture all 4 `HTTPUpstream.Do` arguments, and verify all scenarios `(a)` through `(i)` in `design.md` Section 4.7.

## 3. Validation Commands and Review Gates

1. Validate Trellis context manifests:
   - `python3 ./.trellis/scripts/task.py validate .trellis/tasks/12-28-mistral-acp-concurrency`
2. Run the project build and all five flat Mistral test suites (grouped `-run` suites via `tests/support.py`, omitting manual unfiltered `go test` per `.trellis/spec/plugins/delivery-and-patches.md:21-22`):
   - `UPSTREAM_TAG=v0.2.33 python3 scripts/build.py`
3. Copy `dist/build/<os>-<arch>/sub2api-plugins-v0.2.33-<os>-<arch>[.exe]` to an isolated `/tmp` path and verify `-version` CLI startup and clean exit.
4. Pass `Gate 2` (`trellis-check` independent read-only review, recording independent build/test evidence for reuse).
5. In Stage 3, run the approved isolated `/tmp` real `vibe-acp` `3.2.0` + `omp` CLI multi-turn loopback verification comparing the final patched candidate against both original `HEAD:0003` and original `HEAD:0004` (compiled strictly via isolated `scripts/build.py`), then pass fresh zero-context `Gate 3`.

## 4. Safe Staging and Failure Recovery

- Keep candidate patch generation in `/tmp` until `git apply --check --binary` passes across `0001..0006` on clean `v0.2.33`. Fix any hunk mismatch in `/tmp` before writing `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`.
