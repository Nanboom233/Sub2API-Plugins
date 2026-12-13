# Research: v5 Struct De-Overwrapping Plan Audit (`sub2api-mistral-provider`)

- **Query**: Audit `v5-struct-cleanup-plan.md` against actual v5 patches (`0001..0006`), tests, applied worktree (`<tmp>/.sub2api-v5-build-tmp/wt`), upstream `apicompat/types.go`, and Amendments A1–A12 for correctness, concurrency, wire-compatibility, Windows compatibility, missed over-wrapping, and counterproductive cuts.
- **Scope**: Internal (applied v5 worktree, patches `0001..0006`, plugin tests, upstream `apicompat`, Trellis task specs/amendments)
- **Date**: 2026-12-11

---

## Executive Summary

1. **Verified Type Inventory (Exact)**: The v5 patches add **52 top-level Go structs**, **5 local Go structs**, **9 other top-level Go types** (`66` Go types total), and **2 frontend TS types** (`MistralWindow`, `MistralTier`).
2. **Draft Target Count Arithmetic Correction (`52 -> 35`, NOT `~24-26`)**:
   - The draft plan's Expected Outcome (`52 -> ~24-26`, cutting `26-28`) undercounted by ~10 structs because Group C omitted 10 genuinely required structs (`acpBoundedBuf`, `acpToolDef`, `acpToolCall`, `acpTurn`, `acpTurnResult`, `acpAttempt`, `mistralChatRequest`, `mistralChatMessage`, `mistralChatTool`, `mistralChatToolCall`) and assumed `apicompat.Chat*`, `mistralClientInputError`, `acpArchSpec`, and `acpModelCard` might be removable.
   - The **true safe, zero-regression target** is:
     - **Top-level Go structs**: `52 -> 35` (**-17 structs, -32.7%**; `33` non-empty structs + `2` zero-size `struct{}` context keys; or `36` if `mistralEventSink` is kept slimmed).
     - **Local Go structs**: `5 -> 4` (**-2** cut: `toolHash`, `pendingTurn`; **+1** demoted from top-level: `budgetDetail`).
     - **Other top-level Go types**: `9 -> 7` (**-2**: `acpAcquireKind` deleted; 2 quota repo interfaces merged into 1).
     - **Frontend TS types**: `2 -> 2` (unchanged, required by strict TS spec and 0-edit `cnProviders.ts`).
     - **Total Go types**: **`66 -> 46` (-20 types, -30.3%)**, plus **16+ dead/duplicate fields** eliminated (including trimming `mistralChatRequest` from 17 to 5 fields and removing `acpSession.request` so parked sessions stop retaining cold prompts/headers/API keys across the 30s park TTL).
3. **Verdict Summary on Draft Plan**:
   - **High-impact cuts confirmed safe (`APPROVE`)**: All 5 dead fields; `acpCleanupClaim`, `acpAcquire`+`acpAcquireKind` (also drops dead `deadSlot`), `acpUsageMark`, `acpPendingRPC`, `mistralToolIDs`, `mistralACPInstaller`, `acpChildSpec` (via `acpCommand.start`), `acpOutbound` -> `acpRPC`, `acpStderrTail` -> `acpBoundedBuf`, quota repo interface merge, `mistralLaneState` -> multi-return, `acpToolResult` -> `map[string]json.RawMessage`, `toolHash`, `mistralChatRequest` slimming (17 -> 5 fields), `mistralResumeCandidate`, `acpResume` -> `acpTurn` (drops duplicate `fullHash`), `acpWorker` slimming (`session atomic.Pointer`, `manager` pointer, drop `url`), `acpSession.mcpPrefix`, `acpUpdate.client`, `acpAttempt.UpstreamModel` + `acpTurnResult.model`, `acpTapReader.account`.
   - **Mandatory modifications (`MODIFY`)**:
     - `mistralChatMessage` + `mistralWireMessage`: MUST keep `ToolCalls json.RawMessage` (`json:"tool_calls,omitempty"`), `Content` WITHOUT `omitempty`, and `ReasoningContent`/`Reasoning` WITH `omitempty`.
     - `acpParked`: CAN be deleted safely ONLY by keeping `parkedPrefix string` + `parkedCalls []acpToolCall` on `acpWorker` under `m.mu` and reading immutable `sess.accountID`/`sess.configHash` — NEVER read `sess.prefixHash`/`sess.frozenBatch` under `m.mu`.
     - `mistralBudgetDetail`: demote to local `type budgetDetail struct` inside `queryMistralQuota` — NEVER replace `var budget struct` with `map[string]*struct{...}`.
   - **Rejected cuts (`REJECT`)**:
     - `mistralClientInputError` -> sentinel `%w` (pollutes client HTTP 400 text AND triggers `go vet` `printf` non-constant format string failure).
     - `apicompat.ChatMessage`/`ChatTool`/`ChatToolCall` replacement (breaks Mistral `prefix` prefill, object-valued tool `arguments`, non-string `id`, non-bool `strict`, tolerant `tool_calls`, and `content: null`).
     - `acpArchSpec` deletion (7-line table; deleting adds ~15 lines of repeated `switch` branches and degrades cross-arch testability on arm64 hosts).
     - `acpModelCard` deletion (4-line 16-byte value type; storing `UpstreamModelMetadata` retains unrelated maps/strings on `acpWorker.models` and adds nil-pointer noise at 2 sites).
   - **Missed over-wrapping (`CUT FURTHER`)**:
     - `mistralEventSink` (`mistral_acp.go:582`): 14-field single-function closure-struct where 9 fields literally mirror local variables of `forwardViaMistralACP` -> inline into `forwardViaMistralACP` (or at minimum drop `started` + dead `s.state != nil`).
     - `acpSession.request acpTurn` (`mistral_acp_runtime.go:308`): retains full 20-field `acpTurn` (including `system`, `tools`, `headers`, `apiKey`, `resume`) across the 30s park TTL despite only reading `model`, `len(tools)>0` (duplicate of `len(mcpTools)>0`), `account.ID`, and `configHash` -> replace with 3 immutable fields (`model`, `accountID`, `configHash`) and pass `request` directly to `startColdStep`.
     - Local `pendingTurn` (`mistral_http.go:572`): replace with `pendingOrder []string` + `pendingByRaw map[string]string` (deleting entries on observe eliminates `observed map[string]bool` per assistant turn).
     - `acpUpdate.kind` hot-loop map allocation (`mistral_acp_runtime.go:1413`): map `"agent_message_chunk"`/`"agent_thought_chunk"` to `"text"`/`"reasoning"` once in `parseACPSessionUpdate`.
   - **2 Pre-Existing Concurrency Subtleties Found**:
     - `mistral_acp_runtime.go:489-495`: `launchACPWorker` spawns `w.read()` BEFORE `newWorker` assigns `worker.token`, `worker.cap`, `worker.url`, `worker.retireOverflow`. Fix by initializing `manager`, `token`, `cap` inside `launchACPWorker` BEFORE spawning goroutines.
     - `mistral_acp_runtime.go:1567-1568`: `acquireTurn` (`acpAcquireResume`) reads `worker.session` AFTER `m.mu.Unlock()`. Fix by capturing `sess := worker.session.Load()` BEFORE unlock.

---

## Findings

### Files Audited

| File Path | Role / Scope |
|---|---|
| `<scratch>/v5-struct-cleanup-plan.md` | Draft struct de-overwrapping plan under audit |
| `plugins/sub2api-mistral-provider/patches/0001-platform-catalog.patch` | Patch 0001 (`mistral.go`, catalog/pricing/platform hooks) |
| `plugins/sub2api-mistral-provider/patches/0002-runtime-install.patch` | Patch 0002 (`mistral_acp_install.go`, `mistral_acp_proc_{unix,windows}.go`) |
| `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch` | Patch 0003 (`mistral_acp_runtime.go`, `mistral_acp_egress.go`, `mistral_acp_mcp.go`) |
| `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch` | Patch 0004 (`mistral_http.go`, `mistral_acp.go`, gateway hooks) |
| `plugins/sub2api-mistral-provider/patches/0005-quota-account-policy.patch` | Patch 0005 (`mistral_usage.go`, `account_repo_mistral_quota.go`, rate-limit/repo hooks) |
| `plugins/sub2api-mistral-provider/patches/0006-admin-ui.patch` | Patch 0006 (`MistralQuotaCell.vue`, `MistralAccountFields.vue`, `mistralAccount.ts`, UI hooks) |
| `<tmp>/.sub2api-v5-build-tmp/wt/backend/internal/service/mistral*.go` | Applied Go source files matching patches `0001..0005` |
| `<tmp>/.sub2api-v5-build-tmp/wt/backend/internal/repository/account_repo_mistral_quota.go` | Applied repository file matching patch `0005` |
| `<tmp>/.sub2api-v5-build-tmp/wt/backend/internal/pkg/apicompat/types.go` | Upstream `ChatMessage`, `ChatTool`, `ChatToolCall`, `ChatFunction` definitions (`L794-L960`) |
| `<tmp>/.sub2api-v5-build-tmp/wt/backend/internal/service/{upstream_models,openai_gateway_service,openai_upstream_connection_reset,model_rate_limit,cn_provider_quota_service}.go` | Upstream types and Mistral hooks (`A4`, `A7`, rate limits, quota probe) |
| `<tmp>/.sub2api-v5-build-tmp/wt/frontend/src/components/account/MistralQuotaCell.vue` | Frontend TS types `MistralWindow`, `MistralTier` |
| `plugins/sub2api-mistral-provider/tests/test_*.{go,ts}` | All 4 Go test suites and Vitest UI test suite |

---

### Deep Analysis: Correctness, Concurrency, Wire-Compat, Windows & A1–A12 Traps

#### 1. Lock-Order & Concurrency Analysis

1. **`acpWorker.session` vs `acpWorker.activeSess` (`mistral_acp_runtime.go:210, 225, 240-250, 1524, 1568, 1818, 1868`)**:
   - Currently duplicated: `session *acpSession` (under `m.mu`) and `activeSess atomic.Pointer[acpSession]` (for lock-free `w.read()` at `L976` and `w.answerCallback()` at `L2133`).
   - All writes to `session`/`activeSess` occur under `m.mu` (`attachSessionLocked` at `L1524`, `detachSessionLocked` at `L1818`), EXCEPT `cleanupSession` (`L1868`: `worker.activeSess.CompareAndSwap(sess, nil)`), which is always preceded by `claimCleanupLocked` (`L1555, L1577, L1829, L1840, L1941, L2020`) while `worker.state == acpWorkerCleaning`, making `L1868` a defensive no-op.
   - **Pre-existing bug found at `L1567-1568`**: `acquireTurn` (`acpAcquireResume`) unlocks `m.mu` on `L1567` and then reads `worker.session` on `L1568` (`return worker, worker.session, step, true, nil`).
   - **Safe merge**: Replace both fields with a single `session atomic.Pointer[acpSession]`. All writers still synchronize under `m.mu` (`worker.session.Store(candidate)`, `old := worker.session.Swap(nil)`), `m.mu` readers use `.Load()`, lock-free `w.read()`/`answerCallback()` use `.Load()`, `cleanupSession` keeps defensive `worker.session.CompareAndSwap(sess, nil)`, and `acquireTurn` captures `sess := worker.session.Load()` BEFORE `m.mu.Unlock()`. Zero races under `-race`, zero lock nesting.

2. **`acpWorker.retireOverflow` -> `acpWorker.manager` (`mistral_acp_runtime.go:211, 489-495, 626, 976-977`)**:
   - **Pre-existing race found at `L489-495`**: `launchACPWorker` spawns `go w.read()` (`L626`) BEFORE `newWorker` sets `worker.token`, `worker.cap`, `worker.url`, `worker.retireOverflow` (`L494-495`).
   - **Safe fix**: Pass `m *mistralACPManager`, `token`, `capability` into `launchACPWorker` (or make it `(m *mistralACPManager) launchWorker(...)`) so all immutable fields are written to `&acpWorker{...}` BEFORE spawning any goroutine. Derive `m.url + "/w/" + worker.cap` at `L1702` (matching `L1716`), dropping `retireOverflow` and `url`.

3. **`acpParked` under `m.mu` vs `acpSession.mu` (`mistral_acp_runtime.go:193-198, 229, 769-790, 1276-1279, 1564, 1819, 1929`)**:
   - **3-lock non-nesting invariant**: `m.mu`, `w.mu`, and `s.mu` must NEVER nest.
   - `s.prefixHash` and `s.frozenBatch` are mutated under `s.mu` (`beginResumedStep` `L363-365`, `freezeLocked` `L277`). Even while `worker.state == acpWorkerParked`, `serveMCP` (`L452`) and `w.read()` -> `applyUpdate` (`L1091`) lock `s.mu`. Reading `s.prefixHash` or `s.frozenBatch` under `m.mu` would be a **data race**; locking `s.mu` under `m.mu` would violate the non-nesting rule.
   - However, `accountID` and `configHash` are immutable session metadata written once in `newACPSession` BEFORE `worker.session.Store(candidate)` (and become 100% untouched after construction once `acpSession.request` is replaced by immutable `model`, `accountID`, `configHash`!).
   - **Safe cut**: Delete `acpParked` struct, keep `parkedPrefix string` and `parkedCalls []acpToolCall` directly on `acpWorker` (strictly owned by `m.mu`, cleared via `worker.parkedPrefix, worker.parkedCalls = "", nil`), and read immutable `sess.accountID` + `sess.configHash` in `resumeMatches`.

4. **`acpPendingRPC` + `acpRPCResult` (`mistral_acp_runtime.go:283-292, 672-689, 851-902, 986-1000, 1720, 1781`)**:
   - `beforePublish` is only ever non-nil for `session/new` (`L1720`), written before insertion into `w.pending` under `w.mu`, and read only in `w.read()` (`L991`) after `takePending(id)` removes it exclusively under `w.mu` and before `close(result.done)`.
   - `acpSession.prompt` (`L326`, embedded value `acpRPCResult`) has `beforePublish == nil` and is registered at most once per session (`L1781`).
   - **Safe merge**: Move `beforePublish func(acpRPC) error` onto `acpRPCResult`, set it in `beginCall` at struct construction `&acpRPCResult{done: make(chan struct{}), beforePublish: beforePublish}`, change `acpWorker.pending` to `map[uint64]*acpRPCResult`, and remove the `beforePublish` parameter from `registerCall`. Zero races.

5. **`acpStep` on resumed turns vs `acpSession.request` (`mistral_acp_runtime.go:308, 372-388, 752-765, 1388-1394, 1565`; `mistral_acp_egress.go:149, 164-165, 188-191`)**:
   - On a resumed turn, a brand-new HTTP request provides fresh `ctx`, `account`, `targetURL`, `apiKey`, and `headers`. `acquireTurn` (`L1565`) constructs a new `acpStep` with that turn's transport fields and `beginResumedStep` (`L362`) attaches `s.step = step` WITHOUT overwriting session state. `serveChat` reads exclusively from `step`.
   - Therefore **`acpStep` MUST retain `account`, `targetURL`, `apiKey`, `headers`**.
   - Conversely, **`acpSession.request acpTurn` is over-retained**: after `startColdStep`, `acpSession` only reads `s.request.model`, `len(s.request.tools) > 0` (exact duplicate of `len(s.mcpTools) > 0` already on `acpSession`!), `s.request.account.ID`, and `s.request.configHash`. Keeping the full `acpTurn` caused parked sessions to retain `system`, `tools`, `headers`, `apiKey`, and `resume` across the 30s park TTL. Passing `request acpTurn` to `startColdStep(ctx, worker, sess, step, request)` and storing only immutable `model string`, `accountID int64`, `configHash string` on `acpSession` fixes this cleanly.

6. **`mistralRequestState.usedACP` vs `sealed` (`mistral.go:308, 310`; `mistral_http.go:821`; `mistral_acp.go:775, 938, 940`)**:
   - Verified via repo-wide `rg`: `usedACP` and `sealed` are ALWAYS written together (`true, true` at `mistral_acp.go:775`; `false, false` at `mistral_http.go:821`) under `state.mu`, and ONLY read together (`if !usedACP || !sealed` at `mistral_acp.go:940`). Deleting `sealed` is 100% behaviorally identical and race-free.

#### 2. Wire / JSON Compatibility & Build Analysis

1. **Merging `mistralChatMessage` + `mistralWireMessage` (`mistral_http.go:66-74, 100-107, 555, 585, 624-693`; `mistral_acp.go:271, 307, 457-464`)**:
   - Inbound `ToolCalls` MUST stay `json.RawMessage` (NOT `[]mistralChatToolCall`), because:
     - `buildMistralHTTPPayload` (`L555, L630`) tolerantly ignores non-array/malformed `tool_calls`.
     - `buildMistralACPTurn` (`L271, L462`) tolerantly disables resume on malformed `tool_calls` instead of returning HTTP 400, and `L307` preserves raw `message.ToolCalls` for `<tool_calls>` cold-prompt history.
   - Outbound `Content` MUST keep `json:"content"` WITHOUT `omitempty` (Mistral requires `"content": null` alongside tool calls at `L658` and `""` at `L617, L660, L678, L689`).
   - Outbound `ReasoningContent` and `Reasoning` MUST have `omitempty`; every `out = append(out, mistralChatMessage{...})` builds a fresh struct literal so they are always `nil` and omitted on the wire.
   - Outbound `ToolCalls` builds a local `var wireCalls []mistralChatToolCall` and assigns `wire.ToolCalls, _ = json.Marshal(wireCalls)` only when `len(wireCalls) > 0`; `L691` (`len(out[last].ToolCalls) == 0`) continues to work identically.

2. **Replacing `mistralChatMessage`/`Tool`/`ToolCall` with upstream `apicompat.Chat*` (`apicompat/types.go:824-897`) — REJECT**:
   - `apicompat.ChatMessage`: lacks `Prefix bool` (`json:"prefix,omitempty"` required at `mistral_http.go:692`), has `Content json.RawMessage` WITH `omitempty`, strict `ToolCalls []ChatToolCall`, and strict `string` `ReasoningContent`/`Reasoning` (breaks array/non-string reasoning and tolerant inbound `tool_calls`).
   - `apicompat.ChatTool` / `ChatFunction`: strict `Strict *bool` (rejects `"strict": "true"` / `"strict": 1` that `mistral_http.go:517-519` deliberately strips) and strict `Description string` (vs `json.RawMessage` in `mistral_http.go:514`).
   - `apicompat.ChatToolCall` / `ChatFunctionCall`: strict `Arguments string` (**breaks object-valued tool arguments** explicitly handled in `mistral_acp.go:473-479`!), strict `ID string` (rejects numeric/null IDs handled at `mistral_http.go:637-640`), and strict `Index *int` (rejects non-int indices sanitized at `mistral_http.go:649-651`).

3. **Replacing `mistralClientInputError` with sentinel `%w` (`mistral.go:354-361`; `mistral_acp.go:744, 849-855`; `mistral_http.go:162, 167, 172, 783, 799`) — REJECT**:
   - `mistralClientInputError` IS needed at `mistral_acp.go:849-855` so deferred `turn.buildColdPrompt` validation errors (15 MiB limit / bad image URL / bad base64 image) returning from `startColdStep` -> `runTurn` -> `ready` become HTTP 400 `invalid_request_error` rather than HTTP 500/502.
   - Replacing it with `fmt.Errorf("%w: "+format, ...)` causes TWO failures:
     1. **Wire message regression**: pollutes all client-facing HTTP 400 error strings (`mistralClientErrorResponse(account, err.Error())`) with the sentinel prefix unless fragile `strings.TrimPrefix` logic is added at every boundary.
     2. **`go vet` build failure**: `fmt.Errorf("%w: "+format, ...)` fails `go vet`'s `printf` analyzer (`non-constant format string in call to fmt.Errorf`), and `fmt.Sprintf(format, args...)` rejects `%w` at `mistral_http.go:162, 167, 172` and `mistral_acp.go:522`.
   - Keeping the 5-line `mistralClientInputError` struct avoids both regressions cleanly.

4. **Unifying `acpRPC` + `acpOutbound` (`mistral_acp_runtime.go:162-178, 812-864, 1951, 2122`; `mistral_acp_mcp.go:409, 419`) — APPROVE**:
   - `serveMCP` (`mistral_acp_mcp.go:419-475`) ALREADY assigns `json.RawMessage` to `response.Result`.
   - The remaining 3 production sites (`registerCall` `L863`, `cancelPrompt` `L1951`, `answerCallback` `L2152`) and 2 fake-agent test sites (`test_mistral_acp_runtime_test.go:149, 195`) trivially marshal `params`/`result` to `json.RawMessage`.
   - Wire check: in Go `encoding/json`, nil/empty `json.RawMessage` with `omitempty` is omitted identically to `nil` `any`. In `registerCall`, marshal `params` (when non-nil) BEFORE locking `w.mu` so marshal errors never leak a pending entry or increment `w.nextID` (and close `result.done` with `result.err = err` on failure if `result != nil`).

5. **`mistralBudgetDetail` (`mistral_usage.go:33-38, 257-264`) — MODIFY (Demote to Local)**:
   - Move `type budgetDetail struct` inside `queryMistralQuota`.
   - **TRAP AVOIDED**: Do NOT replace `var budget struct { Vibe, API *budgetDetail }` with `map[string]*struct{...}`: if Mistral's `/v1/billing/budget` response includes any scalar top-level field (e.g., `"currency": "EUR"`), `json.Unmarshal` into `map[string]*struct{...}` fails completely.

6. **Windows Build Compatibility (`acpChildSpec` in `mistral_acp_proc_windows.go:18-139` & `proc_unix.go:15-67`) — APPROVE**:
   - `proc_windows.go` uses `windows.CreateProcess` + Job Object (no `os/exec`) and reads only `spec.Executable`, `spec.Args`, `spec.Dir`, `spec.Env`.
   - Replacing `acpCommand.child` + `acpChildSpec` with `func (c acpCommand) start(dir string, env []string, extraArgs ...string) (*acpChild, error)` delegating to `startACPChild(executable string, args, env []string, dir string) (*acpChild, error)` in both `proc_unix.go` and `proc_windows.go` works identically on Windows and Unix AND removes the awkward bogus-dir mutation in `smokeACPRuntime` (`mistral_acp_install.go:694-697`).

7. **Amendments A1–A12 & Zero-Breaking-Change Compliance**:
   - **A2 (6-patch split)**: Unifying `acpBoundedOutput` (`0002`) + `acpStderrTail` (`0003`) into `acpBoundedBuf` in `0002` respects the existing `0003 -> 0002` dependency direction with zero cross-patch cycle.
   - **A4 (metadata-driven thinking/cards)**: Keeping `acpModelCard` (and dropping unused `known bool` param on `mistralModelCard`) preserves single-decode `GetUpstreamModelMetadata` and safe defaults `{262144, true, true}`.
   - **A7 (single field on `OpenAIGatewayService` + `openAIUpstreamRetryKey`)**: Keeping `mistralRuntime` and `openAIUpstreamRetryKey` preserves `openai_gateway_service.go` (`+1` struct field) and `openai_upstream_connection_reset.go` (`+4/-0`) untouched.
   - **A9 (`ReverseProxy` tap-reader failure recording)**: Keeping `acpTapReader` (dropping only duplicate `account` field) preserves immediate failure recording inside `Read`.
   - **Zero Breaking Changes**: Only upstream file affected by the cleanup is `model_rate_limit.go` (`L45, L66` in Patch `0005`), keeping the exact same Mistral-guarded 2-line footprint (`a.mistralLane(time.Now())`). Zero edits to `CNProviderQuotaCell.vue`, `cnProviders.ts`, `pricing_service.go`, `openai_model_mapping.go`.

---

