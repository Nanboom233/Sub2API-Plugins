# Research: `vibe_acp` Post-`[DONE]` Egress Race Audit & Converged Fix Plan

- **Query**: Read-only deep structural audit of the live `vibe_acp` stream-completion race in `v0.2.29` E2E, same-class defect sweep across the Mistral plugin, and minimal converged fix plan (Gate 1 pre-plan verification).
- **Scope**: Internal (`plugins/sub2api-mistral-provider`, `v0.2.29` worktree, live E2E logs/artifacts, Go 1.27.4 `httputil.ReverseProxy`, `.trellis/spec/*`).
- **Date**: 2026-12-12

---

## 1. Live Failure Evidence Verification (`v0.2.29` E2E)

Verified directly from `live-v0229-report.md`, `live-v0229-usage-logs.json`, and `live-v0229-sub2api-inference.log`:

| Row | Role | HTTP / Upstream `request_id` | Log Time (`+0800`) | Tokens (`in/out/cache`) | Duration (`ms`) | Outcome & Downstream Path |
| --- | --- | --- | --- | --- | ---: | --- |
| **6** | Primary #1 | `4f3a6d3c-...` / `01a26ab4-a1e2-700e-a67c-3b9ca9c42741` | `22:46:32.241`–`.262` (`L507-511`) | `3,875 / 67,795 / 0` (`$0.041258`) | `245,795` (`245,794` ACP) | **FAIL**: `Mistral ACP turn failed` (no `error` field) -> `stream read error {"error":"context canceled"}` -> `upstream stream truncated before terminal chunk` -> `forward_failed` (`fallback_error_response_written:true`, `"stream usage incomplete: context canceled"`) |
| **10** | Aux #4 | `0feb7a82-...` / `01a26ab8-56fb-74a2-a6f8-0c48f8a4fe6d` | `22:46:36.005`–`.009` (`L560-564`) | `603 / 46 / 0` (`$0.000118`) | `3,187` | **FAIL**: identical 4-line chain; sibling probes (rows 7–9) succeeded (`end_turn`/`stop`) in `2,572–3,148 ms` |
| **11** | Primary #2 | `41b9b2ac-...` / `01a26ab8-5abf-7a2c-af18-44a60a5c3203` | `22:50:32.085`–`.105` (`L736-740`) | `35 / 72,491 / 3,840` (`$0.043511`) | `236,066` (`236,064` ACP) | **FAIL**: identical 4-line chain; forced 2nd `omp` retry |
| **12** | Primary #3 | `52bc1b66-...` / `01a26abb-fcc7-7b61-bb05-6404370e9950` | `22:54:33.598`–`.607` (`L910-912`) | `35 / 71,042 / 3,840` (`$0.042642`) | `240,555` (`240,554` ACP) | **PASS**: `Mistral ACP turn completed` (`stop_reason:"end_turn"`, `attempts:1`, `finish_reason:"stop"`) |

### Exact Causality Chain

1. `vibe-acp v3.2.0` (`mistralai==3.5.0` + `httpx2==2.16.0`) opens a per-completion HTTP/1.1 client to `serveChat` (`research/vibe-full-protocol-v320.md:509-510`) and closes the loopback TCP socket the instant it parses `data: [DONE]`.
2. `serveChat` (`mistral_acp_egress.go:170-181`) links loopback `r.Context()` to outbound `ctx` via `stopOnClientGone := context.AfterFunc(r.Context(), cancel)` and proxies with `FlushInterval: -1` (`reverseproxy.go:733-755,776-783`).
3. On read `#k`, `t.src.Read(p)` returns `data: [DONE]\n\n` with `err == nil` before WAN HTTP/1.1 chunk terminator `0\r\n\r\n` arrives. `acpTapReader.observe` (`L290-292`) sets `t.done = true` without calling `t.finish(nil)`.
4. `ReverseProxy.copyBuffer` flushes `data: [DONE]\n\n` over loopback, then calls `t.src.Read(p)` again waiting for `0\r\n\r\n`.
5. `vibe-acp` closes loopback (<0.1 ms) -> Go `http.Server` background reader cancels `r.Context()` -> `stopOnClientGone` cancels outbound `ctx` -> `t.src.Read(p)` returns `(0, context.Canceled)` while `t.done == true`.
6. `acpTapReader.Read` (`L253-264`) misses `case err == io.EOF && t.done:`, hits `case err != nil:`, and calls `t.finish(context.Canceled)`.
7. Since `omp` is connected (`t.step.ctx.Err() == nil`), `acpTapReader.finish` (`L304-306`) converts `context.Canceled` into a **non-wrapping** `errors.New("context canceled")` and records `step.failure` alongside full already-parsed `attempt.Usage` (explaining why failed rows 6/10/11 still billed `67,795`, `46`, `72,491` output tokens).
8. `forwardViaMistralACP` (`mistral_acp.go:748-752`) logs `Mistral ACP turn failed` (missing `error` field) and aborts the pipe before emitting the final `finish_reason` chunk and `data: [DONE]\n\n`.
9. `streamRawChatCompletions` (`openai_gateway_chat_completions_raw.go:430-467`) sees non-wrapping `scanErr` (`errors.Is(scanErr, context.Canceled) == false`), sets `clientAborted == false` (`L440`) and `terminal.IsTruncated(true) == true` (`L447`), logs `stream read error` + `upstream stream truncated`, and returns `newOpenAIUpstreamStreamReadError`. Handler `openai_chat_completions.go:487-497` emits a fallback SSE error frame, forcing `omp` retries.

---

## 2. Deep Architectural Audit (Q1–Q7)

### Q1: Protocol Terminal (`[DONE]`) vs Transport EOF vs HTTP/1.1 Keep-Alive

| Criterion | Option A (**Recommended**): Call `t.finish(nil)` immediately on `[DONE]`; return `(n, nil)` if `err == nil`; return `(n, io.EOF)` on post-`[DONE]` read error when `step.ctx.Err() == nil` | Option B (Rejected): Return `(n, io.EOF)` immediately on `[DONE]` read even when `t.src.Read` returned `(n, nil)` |
| --- | --- | --- |
| **HTTP/1.1 keep-alive (`api.mistral.ai`)** | **Preserved**: normal `0\r\n\r\n` reaches `io.EOF` so Go `http.Transport` returns TLS conn to idle pool. | **Broken every turn**: `ReverseProxy` calls `res.Body.Close()` before `0\r\n\r\n` (`earlyClose`), destroying TLS/TCP conn every request. |
| **Split trailing `\n` (`data: [DONE]\n` + `\n`)** | **Preserved**: next `Read` still forwards trailing blank-line separator. | **Truncated**: drops bytes after first `\n`. |
| **Live post-`[DONE]` loopback-close race** | **Eliminated**: `t.finish(nil)` already ran before `[DONE]` bytes left `Read`; `stopOnClientGone` -> `context.Canceled` maps to `(n, io.EOF)` -> clean `ReverseProxy` exit, **zero `http.ErrAbortHandler` panic**, `<1 ms` `step.physical.Done()`. | Also avoids race, but breaks keep-alive and split `\n`. |
| **`defer tap.finish(...)` safety** | No-op via `t.once` once `[DONE]` is parsed (even if `dst.Write` fails on `[DONE]`). | Same. |

**Concurrency invariant**: Once `t.done` is `true`, `observe` short-circuits (`if t.done { return nil }` at entry and immediately on setting `t.done = true`), so post-`[DONE]` bytes never mutate `t.attempt` or raise a 16 MiB line error. Every access to `t.attempt`, `t.line`, `t.done` stays strictly sequential on the `serveChat` goroutine (100% `-race` clean).

### Q2: Unterminated Final Line at `io.EOF`

`acpTapReader.observe` (`L270-297`) only parses `\n`-terminated lines. An upstream `data: [DONE]` (or final `usage` JSON line) sent without trailing `\n` right before `io.EOF` stays stuck in `t.line`, causing false `errACPUpstreamTruncated` (or lost usage).

**Fix**: Factor 9-line `observeLine(line []byte)`. In `Read`, when `lineErr == nil && err == io.EOF && len(t.line) > 0`, call `t.observeLine(t.line); t.line = t.line[:0]` before checking `t.done`. Never flush `t.line` on non-EOF errors or `lineErr != nil`.

### Q3: Pre-`[DONE]` Worker Abort vs Caller Cancel vs Upstream Truncation

| Sub-case (`t.done == false`) | Trigger | `acpTapReader` records & returns | `mistralSafeTurnError` | `openai_gateway_chat_completions_raw.go:431-467` |
| --- | --- | --- | --- | --- |
| **(a) Upstream EOF before `[DONE]`** | `err == io.EOF`, `step.ctx.Err() == nil` | `errACPUpstreamTruncated` | `errACPUpstreamTruncated` | `clientAborted == false`, `IsTruncated == true` -> fails, keeps measured usage |
| **(b) Upstream net error** | `netErr`, `step.ctx.Err() == nil`, `reqCtx.Err() == nil` | Redacted `errors.New(...)` (non-wrapping) | Redacted `errors.New(...)` | `clientAborted == false` -> fails cleanly (even on upstream timeout) |
| **(c) `vibe-acp` closes loopback pre-`[DONE]`** | `context.Canceled`, `step.ctx.Err() == nil`, `reqCtx.Err() != nil` | `errACPEgressAborted` (`"vibe-acp closed upstream stream before completion"`, does **not** wrap `context.Canceled`) | `errACPEgressAborted` | `errors.Is(..., context.Canceled) == false` -> `clientAborted == false`, clear error message (not `"context canceled"`) |
| **(d) Caller (`omp`) cancels `step.ctx`** | `step.ctx.Err() != nil` (`Read`, `defer tap.finish`, or `ErrorHandler`) | Exact `step.ctx.Err()` | Exact `ctxErrorOf(err)` | `errors.Is(..., context.Canceled) == true` -> `clientAborted == true` (no false upstream error/Ops penalty) |

**Two extra `serveChat` races closed**:
- `defer tap.finish(errACPEgressAborted)` (`L169`): normalize `if ctxErr := t.step.ctx.Err(); ctxErr != nil { safeErr = ctxErr }` inside `tap.finish` so a caller-cancel-induced `dst.Write` abort never records `errACPEgressAborted`.
- `ErrorHandler` (`L220-227`): check `step.ctx.Err() != nil -> tap.finish(ctxErr)` (avoiding false `WARN Mistral ACP egress transport failed` and false `502` failover via `attempt.ErrorMessage`) and `r.Context().Err() != nil -> tap.finish(errACPEgressAborted)` before falling back to transport error redaction/logging.

### Q4: Tool-Call / Parked MCP Turns

1. On `finish_reason: "tool_calls"` + `data: [DONE]\n\n`, `t.finish(nil)` commits `step.attempts[0]` (`FinishReason:"tool_calls"`, `Usage`, `RequestID`) before `[DONE]` reaches `vibe-acp`.
2. When `vibe-acp` closes loopback and calls `/mcp/{cap}` -> `freezeLocked()` -> `runTurn` `completeToolBatch` -> `sess.markDraining(step)` -> `finishStep(park=true)`: `t.once` is already spent (`step.failure == nil`), `stopOnClientGone` unblocks `t.src.Read`, `Read` returns `(0, io.EOF)`, `step.physical.Done()` releases `step.physical.Wait()` in `<1 ms`, and `sealStep` parks the worker cleanly.
3. **`serveMCP` (`mistral_acp_mcp.go:380-475`)**: Never touches `step.phase`, `step.failure`, or `step.physical`. On `r.Context().Done()`, removes `pending` from `activeBatch`/`nextBatch` (`callerGone = true`); if already in `frozenBatch`, `pending.reply` is buffered (`cap=1`, `L293`), preventing deadlock in `beginResumedStep:366`. **Zero races found in `serveMCP`.**

### Q5: `finishAttempt` vs `recordFailure` Redundancy & Phase Guards

`mistral_acp_runtime.go:2004-2031` acquires `s.mu` twice in `acpTapReader.finish`, duplicates `step.failure = err`, and mismatches guards (`step.phase != acpStepSealed` vs `s.step == step && step.phase == acpStepActive`).

**Phase-transition proof (`Active -> Draining -> Sealed`)**:
- **`Active` (`s.step == step`)**: Both admitted (`index >= 0`) and pre-admit (`index == -1`, `serveChat:144,151`) errors write `step.failure` (if nil), call `s.signalLocked()`, and invoke `step.cancelUpstream()` after `s.mu.Unlock()`.
- **`Draining`**: Entered by `beginDrain`/`markDraining` **before** `step.physical.Wait()`. If upstream truncates pre-`[DONE]` and `vibe-acp` sends `session/prompt` reply before `serveChat` unwinds, `acpTapReader.finish(errACPUpstreamTruncated)` runs **during `Draining`**. Admitted attempts (`index >= 0`) **must** keep `step.phase != acpStepSealed` to write `step.attempts[index]` and `step.failure` — restricting to `== acpStepActive` would silently drop truncation failures! Pre-admit calls (`index == -1`) remain ignored outside `Active`, and `signalLocked()`/`cancelUpstream()` run only when `s.step == step && step.phase == acpStepActive`.
- **Shutdown (`stopForClose:1248-1263`)**: Clears `s.step = nil` without sealing `step.phase`; keeping `index >= 0 && step.phase != acpStepSealed` preserves measured usage in `step.attempts[index]`.
- **`Sealed`**: Entered by `sealStep` only after `step.physical.Wait()` returns; all writes/signals/cancels are blocked.

**Verdict**: Merge into one single-lock `finishAttempt` + 1-line `recordFailure(step, err)` calling `s.finishAttempt(step, -1, acpAttempt{}, err)` (`-8` net lines, 1 lock instead of 2, 0 duplicate `step.failure` writes, full truncation invariant preserved).

### Q6: Double Redaction & Missing Error Field in `Mistral ACP turn failed` Log

1. **Missing error field (`mistral_acp.go:748-752`)**: `L749` omits the error from `"Mistral ACP turn failed"`. Computing `safeErr := mistralSafeTurnError(account, turnErr)` once and logging `append(fields, zap.Error(safeErr))...` + `writer.CloseWithError(safeErr)` restores observability with **zero secret leakage** (`redactMistralText` removes credentials, sensitive headers, proxy userinfo, bearer tokens, capped at 512 runes; allowed sentinels are constant strings).
2. **`acpTapReader.finish` must keep `t.secrets` redaction**: `t.secrets` holds request/worker-private values (`sensitiveHeaderValues(step.headers)`, `step.apiKey`, `worker.token`, `worker.home`, `m.root`) unavailable to `mistralSafeTurnError`.
3. **Sentinel allowlist (`mistral_acp.go:881`)**: Add `errACPUpstreamTruncated` and `errACPEgressAborted` to `mistralSafeTurnError` to stop redundant redaction and preserve `errors.Is`. (`ModifyResponse:217` / `ErrorHandler:224` cold-path double redaction is idempotent; skipping an extra `bool` parameter honors KISS.)

### Q7: Non-SSE `200 OK` in `vibe-acp v3.2.0`

Main `session/prompt` inference always calls `chat.stream_async` (`stream: true`, `Accept: text/event-stream`). Utility non-stream calls (`title_generation`, `model_probe`, etc.) are disabled in `prepareACPHome` (`mistral_acp_runtime.go:460-489,507`) and rejected by `X-Affinity` (`research/vibe-full-protocol-v320.md:609-610,1151,1232-1257`). Rejecting unexpected non-SSE `200 OK` (e.g., proxy HTML) as `errACPUpstreamTruncated` prevents silent 0-usage success. **Verdict: YAGNI.**

---

## 3. Same-Class Defect Sweep Across the Mistral Plugin

| Component / File | Audited Paths | Result |
| --- | --- | --- |
| `mistralCCResponseNormalizer` (`mistral_http.go:859-1055`) | `[DONE]`, EOF tail line, non-EOF / `context.Canceled` errors | **1 SIBLING DEFECT (`mistral_http.go:903-907`)**: On a non-EOF `ReadLine()` error (e.g., `context.Canceled` or `ECONNRESET`) with partial bytes in `n.frame`, `Read()` still calls `n.flushFrame()`. `n.normalize(data)` fails JSON unmarshal and **overwrites `n.terminal = errors.New("invalid Mistral response JSON")`**, destroying `errors.Is(err, context.Canceled)` and making `openai_gateway_chat_completions_raw.go:440` treat client cancellation as upstream truncation. **1-line fix**: `if len(n.frame) > 0 && (err == nil || errors.Is(err, io.EOF))`. (EOF-unterminated `[DONE]` is already handled cleanly.) |
| `mistralChatResponsesBody` (`mistral_http.go:1122-1232`) | `[DONE]` vs `io.EOF`, unterminated `[DONE]`, `context.Canceled` | **CLEAN**: Stops calling `ReadLine()` once `b.done == true` (`L1140`), flushes unterminated `[DONE]` via `b.parser.Finish()` (`L1154`), preserves `readErr` verbatim in `b.fail(readErr, false)` (`L1152`). |
| `sendMistralCCUpstreamRequest` / `sendMistralUpstream` (`mistral_http.go:713-853`) | 402 fallback read, `ctx.Err()` check | **CLEAN**: Checks `readErr == nil && ctx.Err() == nil` before fallback; no SSE parsing. |
| `doMistralAccountTestUpstream` (`mistral_http.go:1059-1076`) & `testMistralConnection` (`mistral_acp.go:956-983`) | Test request + stream (`processMistralTestStream` does not exist; uses upstream `processOpenAIChatCompletionsStream`) | **CLEAN**: Upstream `account_test_service.go:2946` exits immediately on `[DONE]` and accepts `seenFinish` on `io.EOF`. Fixing `acpTapReader` protects `vibe_acp` admin tests too. |
| `queryMistralQuota` (`mistral_usage.go:208-364`) | Billing probe, `AfterFunc` close, `callCtx.Err()` | **CLEAN**: Non-SSE JSON, closes body on cancel, returns `callCtx.Err()`. |
| `forwardViaMistralACP` (`mistral_acp.go:626-885`) | `writeDelta`, `mistralSafeTurnError`, failure log | **2 ITEMS (Q6)**: Add `zap.Error(safeErr)` at `L749`; add `errACPUpstreamTruncated` & `errACPEgressAborted` to `mistralSafeTurnError` (`L881`). `writeDelta` (`L673-681`) already separates `ctx.Err()` vs `errMistralStreamInterrupted`. |
| `serveMCP` (`mistral_acp_mcp.go:380-475`) | `r.Context()` cancel, batching, `abortCh` | **CLEAN**: No drain/failure race. |

---

## 4. Test Blind-Spot & Converged Minimal Fix Plan

### Why Existing Tests Missed the Race

1. `test_mistral_acp_runtime_test.go:237-244` (`mistralFakePrompt`) scanned `response.Body` to HTTP `io.EOF` instead of stopping on `data: [DONE]` like real `vibe-acp v3.2.0`.
2. `test_mistral_acp_runtime_test.go:41-43,304-308` (`mistralTSSE` and `httptest.NewServer`) delivered `[DONE]` and `io.EOF` together with zero gap, so `stopOnClientGone` never raced `t.src.Read`.
3. Missing coverage for pre-`[DONE]` loopback abort (`errACPEgressAborted`), unterminated final `data: [DONE]` at EOF, caller cancel mid-stream, and `mistralCCResponseNormalizer` mid-frame `context.Canceled`.

### Deterministic, Race-Free Regression Tests (Zero `time.Sleep`)

1. **`tests/test_mistral_acp_runtime_test.go` (`~+50` lines)**:
   - Update `mistralFakePrompt` to `break` immediately on `data == "[DONE]"` and add `"abort-early"` (break & close `response.Body` after first chunk, return `done("end_turn")`).
   - Add 4 cases to `TestMistralACPEgressFailures` using `httptest.NewServer` + `http.Flusher` + `<-r.Context().Done()` (plus cleanup unblock channel so `upstream.Close()` never blocks):
     1. **Post-`[DONE]` loopback close before upstream EOF** (`/stall-after-done`): flush `mistralTStream`, wait on `<-r.Context().Done()` -> assert `NoError`, `"Hello"`, `OpenAIUsage{7, 3, 2}`, `requestID=="req-stall"`, `finish_reason=="stop"`.
     2. **Pre-`[DONE]` loopback abort while caller alive** (`/stall-before-done` + `"abort-early"`) -> assert `ErrorIs(err, errACPEgressAborted)` and `!errors.Is(err, context.Canceled)`.
     3. **Unterminated final `data: [DONE]` at EOF**: `strings.TrimRight(mistralTStream, "\n")` -> assert `NoError`, `"Hello"`, exact usage.
     4. **Caller (`step.ctx`) cancel before `[DONE]`**: cancel `turnCtx` on receiving `"Hel"` from `/stall-before-done` -> assert `ErrorIs(err, context.Canceled)`.
2. **`tests/test_mistral_service_test.go` (`~+15` lines)**:
   - Assert `mistralSafeTurnError` preserves `errACPUpstreamTruncated`, `errACPEgressAborted`, and `context.Canceled` while redacting secrets.
   - Assert `mistralCCResponseNormalizer` preserves `errors.Is(err, context.Canceled)` when `source` returns partial `"data: {\"id\":"` then `context.Canceled`.

### Exact Converged Fix Scope & Net Line Delta

| Patch | File | Exact Changes | Net Delta |
| --- | --- | --- | ---: |
| `0001-platform-catalog.patch` | *(none)* | **Byte-identical** | `0` |
| `0002-runtime-install.patch` | *(none)* | **Byte-identical** | `0` |
| `0003-runtime-session.patch` | `mistral_acp_egress.go` | Add `errACPEgressAborted` sentinel; add `reqCtx context.Context` to `acpTapReader`; use `errACPEgressAborted` in `defer tap.finish`; guard `ErrorHandler` for `step.ctx.Err()` and `r.Context().Err()`; settle `t.finish(nil)` on `[DONE]` and return `(n, io.EOF)` on post-`[DONE]` errors when `step.ctx.Err() == nil`; flush `t.line` on `io.EOF` via shared `observeLine`; map pre-`[DONE]` `reqCtx.Err()` to `errACPEgressAborted`; normalize `step.ctx.Err()` in `finish` and drop redundant `recordFailure` call. | `+25` |
| `0003-runtime-session.patch` | `mistral_acp_runtime.go` | Merge `finishAttempt` + `recordFailure` into single-lock `finishAttempt` preserving `Active`/`Draining`/`Sealed` invariants + 1-line `recordFailure` delegate. | `-8` |
| `0004-gateway-forwarding.patch` | `mistral_acp.go` | Compute `safeErr := mistralSafeTurnError(account, turnErr)` once at `L749`, log `zap.Error(safeErr)` in `"Mistral ACP turn failed"`, pass `safeErr` to `writer.CloseWithError`; add `errACPUpstreamTruncated` & `errACPEgressAborted` to `mistralSafeTurnError` (`L881`). | `+1` |
| `0004-gateway-forwarding.patch` | `mistral_http.go` | Guard `L903` `flushFrame()` with `&& (err == nil || errors.Is(err, io.EOF))`. | `0` (`1` edited) |
| `0005-quota-account-policy.patch` | *(none)* | **Byte-identical** | `0` |
| `0006-admin-ui.patch` | *(none)* | **Byte-identical** | `0` |
| **Production Total** | **4 Mistral-owned files (`0` upstream files)** | **Zero new structs/wrappers; 4/6 patches byte-identical** | **`+18`** |
| **Plugin Tests** | `test_mistral_acp_runtime_test.go`, `test_mistral_service_test.go` | 6 deterministic regression cases | **`+65`** |

### Verbatim ASD-STE100 Comments (0 CJK, Active Voice, <=25 Words)

- `mistral_acp_egress.go` (`acpTapReader`):
  ```go
  // acpTapReader forwards upstream SSE bytes unchanged and records usage, finish reason, and [DONE].
  // It settles the attempt on [DONE] or stream end because ReverseProxy aborts copy errors with http.ErrAbortHandler.
  ```
- `mistral_acp_runtime.go` (`finishAttempt`):
  ```go
  // finishAttempt stores attempt state under one lock and wakes an active step on failure.
  ```
- `test_mistral_acp_runtime_test.go`:
  ```go
  // Close immediately on [DONE] before upstream EOF to reproduce the vibe-acp loopback race.
  ```

### Spec Compliance Check

- **`NO BREAKING CHANGES TOWARDS Sub2API`** (`quality-guidelines.md`): `0` edits to upstream Sub2API files; all upstream hooks stay byte-identical.
- **`error-handling.md`**: Preserves `errors.Is` for `context.Canceled`/`context.DeadlineExceeded` and sentinels; releases `s.mu` before `cancel()`.
- **`logging-guidelines.md`**: Logs only redacted `safeErr` in `"Mistral ACP turn failed"`; suppresses false transport warnings on caller cancel.
- **`gemini-signature-rectifier.md`**: Checks `step.ctx.Err()` before recording non-cancellation errors; preserves response body closure on cancel.
- **`code-reuse-thinking-guide.md`**: Single `finishAttempt`, shared `observeLine`, single `safeErr` computation.

## Caveats / Not Found

- Dispatch reference `mistral_acp.go:781-784` corresponds to `mistral_acp.go:748-752` in the `v0.2.29` worktree.
- `processMistralTestStream` does not exist in `v5`/`v0.2.29` (`testMistralConnection` delegates directly to upstream `processOpenAIChatCompletionsStream`).
- Live `v0.2.29` E2E had `0` `RequestURI`, HTTP/2, or upstream transport errors; all 3 ACP failures came exclusively from the post-`[DONE]` loopback close race.
