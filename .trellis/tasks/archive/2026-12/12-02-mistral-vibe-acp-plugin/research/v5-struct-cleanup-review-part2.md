# Research: v5 Struct De-Overwrapping Plan Audit — Part 2 (Verdict Table, Inventory & Constraints)

## Item-by-Item Verdict Table (Draft Plan + Missed Items)

### Group A — Definite Cuts

| Plan Item | Target (`file:line`) | Verdict | Exact Reason & Action |
|---|---|---|---|
| A1.1 | `mistralLaneState.Mode` (`mistral.go:200`) | **APPROVE** | 0 reads; eliminated completely when `mistralLaneState` is dropped (A3.4). |
| A1.2 | `mistralChatRequest.stream` (`mistral_http.go:115`) | **APPROVE** | 0 reads (`stream bool` passed as parameter); deleted as part of B4d. |
| A1.3 | `mistralACPManager.beforeParkPublish` (`mistral_acp_runtime.go:158`) | **APPROVE** | 0 callers in prod or tests (`rg` verified). Delete field and `L1914-1916` check. |
| A1.4 | `mistralACPManager.drainTimeout` (`mistral_acp_runtime.go:144`) | **APPROVE** | Always `2 * time.Second`, 0 overrides. Replace with `const acpDrainTimeout = 2 * time.Second`. |
| A1.5 | `mistralRequestState.sealed` (`mistral.go:310`) | **APPROVE** | 100% identical lifecycle to `usedACP` (`mistral_acp.go:775, 938, 940`; `mistral_http.go:821`), same lock (`state.mu`). Delete `sealed`. |
| A2.1 | `acpCleanupClaim` (`mistral_acp_runtime.go:390`) | **APPROVE** | All 6 callers already hold `worker`. Change `claimCleanupLocked` to return `*acpSession`, `runCleanup(worker, sess)`. In `close()` (`L2008-2029`), collect `[]func()` (or parallel slices) under `m.mu`, then launch goroutines after unlock. |
| A2.2 | `acpAcquire` + `acpAcquireKind` (`mistral_acp_runtime.go:1309-1324`) | **APPROVE** | Single caller (`acquireTurn:1547`); `deadSlot` is dead and `slot` is only used for spawn. Replace `nextAcquireLocked` with 4 local pointers (`dead, resume, idle, evict *acpWorker`) + `spawnSlot int` matching exact priority `dead > resume > idle > spawn > evict > wait`. Deletes both struct AND enum. |
| A2.3 | `acpUsageMark` (`mistral_acp_runtime.go:277`) | **APPROVE** | Single field on `acpSession`, 2 sites (`L1067`, `L1255`). Inline `usageReported`, `usageCumulative`, `usageKnown` on `acpSession`. |
| A2.4 | `acpPendingRPC` (`mistral_acp_runtime.go:289`) | **APPROVE** | Move `beforePublish func(acpRPC) error` onto `acpRPCResult` (initialized in `beginCall`), change `acpWorker.pending` to `map[uint64]*acpRPCResult`, drop `beforePublish` param from `registerCall`. Race-free (single-owner removal under `w.mu`). |
| A2.5 | `mistralToolIDs` (`mistral_http.go:287`) | **APPROVE** | 0 test refs; only used in `buildMistralHTTPPayload` (`L551, L641, L759`). Replace with local `prefix`, `seq`, `reverse` + 10-line closure. |
| A2.6 | `mistralClientInputError` (`mistral.go:354`) | **REJECT** | Sentinel `%w` pollutes client HTTP 400 messages AND fails `go vet` (`printf` non-constant format string on `"%w: "+format`; `Sprintf` rejects `%w` used at `mistral_http.go:162,167,172`, `mistral_acp.go:522`). Keep 5-line struct. |
| A2.7 | `mistralBudgetDetail` (`mistral_usage.go:33`) | **MODIFY** | Demote to local `type budgetDetail struct` inside `queryMistralQuota` (removes 1 top-level struct). Do NOT replace `var budget struct` with `map[string]*struct{...}` (breaks on non-object top-level JSON fields). |
| A2.8 | `acpRoundTripper` (`mistral_acp_egress.go:117`) | **APPROVE** | Verified upstream `internal/service` has no non-test `RoundTripper` func adapter (only in `*_test.go`). Keep 2-line func type. |
| A2.9 | `mistralACPInstaller` (`mistral_acp_install.go:90`) | **APPROVE** | Instantiated once in prod (`mistral_acp_runtime.go:452`) and once in test (`test_mistral_acp_runtime_test.go:389`, never performs HTTP). Replace with `ensureACPRuntime(ctx, root)` + plain helpers; removes redundant `p.client` cloning (`L268-275`) and duplicate `filepath.Abs` (`L339`). Update 1 test line. |
| A2.10 | `acpChildSpec` (`mistral_acp_install.go:49`) | **APPROVE** | Replace `command.child` + `acpChildSpec` with `command.start(dir string, env []string, extraArgs ...string) (*acpChild, error)` -> `startACPChild(executable string, args, env []string, dir string)` in both `proc_unix.go` and `proc_windows.go`. Windows-compatible (`CreateProcess` uses those exact 4 values) and cleans up `smokeACPRuntime` (`L694-697`). |
| A2.11 | `acpArchSpec` (`mistral_acp_install.go:37`) | **REJECT** | 7 lines total (`L37-44`); passed across 4 functions + `test_mistral_acp_runtime_test.go:421` (`amd64` table lookup on arm64 hosts). Deleting adds ~15 lines of repeated `switch` branches and hurts cross-arch testing. Keep. |
| A3.1 | `acpRPC` + `acpOutbound` (`mistral_acp_runtime.go:162-178`) | **APPROVE** | Unify into ONE `acpRPC` (`Params`/`Result` as `json.RawMessage`). `serveMCP` already uses `json.RawMessage`; marshal at 3 prod sites (`registerCall` before `w.mu`, `cancelPrompt`, `answerCallback`) + 2 test sites (`test_mistral_acp_runtime_test.go:149, 195`). |
| A3.2 | `acpBoundedOutput` (`mistral_acp_install.go:671`) + `acpStderrTail` (`mistral_acp_runtime.go:253`) | **APPROVE** | Unify into ONE `acpBoundedBuf` (`mu`, `data`, `limit`, `tail bool`) in `mistral_acp_install.go` (Patch `0002`), reused by `acpWorker.stderr` in `mistral_acp_runtime.go` (Patch `0003`). `startupError` uses `w.stderr.String()`. Always initialize non-zero `limit`. |
| A3.3 | `mistralQuotaSnapshotRepository` + `mistralQuotaResetRepository` (`mistral_usage.go:98-104`) | **APPROVE** | Both concrete `*accountRepository` and test stub `mistralSvcRepo` (`test_mistral_service_test.go:76, 86`) implement both methods; upstream mocks implement neither. Merge into ONE `mistralQuotaRepository`. |
| A3.4 | `mistralLaneState` (`mistral.go:199`) | **APPROVE** | Drop struct (matches `user-slimdown-ledger.md` Item #4). Merge `resolveMistralLaneState` into `(a *Account) mistralLane(now time.Time) (lane mistralLane, canFallback bool, blockedUntil time.Time, err error)` and simplify `mistralPrimaryLaneState` to `mistralPrimaryLane(mode string) mistralLane`. Update `mistral_http.go:765-809`, `model_rate_limit.go:45, 66`, `test_mistral_service_test.go:227, 234, 245`. |

### Group B — Cross-Package DTO Leftover Cuts

| Plan Item | Target (`file:line`) | Verdict | Exact Reason & Action |
|---|---|---|---|
| B4a | Merge `mistralChatMessage` + `mistralWireMessage` (`mistral_http.go:66, 100`) | **MODIFY** | Merge into ONE `mistralChatMessage`, **MANDATORY**: keep `ToolCalls json.RawMessage` (`json:"tool_calls,omitempty"`), keep `Content json.RawMessage` WITHOUT `omitempty`, put `omitempty` on `ToolCallID`, `Name`, `Prefix`, `ReasoningContent`, `Reasoning`. Marshal local `wireCalls` into `wire.ToolCalls` when non-empty. |
| B4b | Drop `acpToolResult` (`mistral_acp_mcp.go:46`) | **APPROVE** | Use `map[string]json.RawMessage` directly. Eliminates `byID` rebuild (`mistral_acp_mcp.go:368-371`) and redundant `seen` map in resume detection (`prev != nil` detects duplicates since non-null content is always `len >= 2`). Update `test_mistral_acp_runtime_test.go:357`. |
| B4c | Drop local `toolHash` (`mistral_acp.go:491`) | **APPROVE** | Same 3 fields as `acpToolDef`; internal SHA-256 `configHash` is never persisted or asserted literally. Hash sorted canonicalized `[]acpToolDef` directly. |
| B4d | Trim `mistralChatRequest` (`mistral_http.go:111-129`) | **APPROVE** | Trim from 17 fields to 5 (`fields`, `model`, `wireModel`, `messages`, `tools`). Read single-use scalars via `mistralField[T]` (`mistralCoerceEffort` already trims/lowercases `effort`). Add tiny `maxTokens() *int` and `sampling() (*float64, *float64, bool)` helpers to keep HTTP + ACP rules DRY. Safe across 402 fallback (neither lane mutates `req.fields`). |
| B4e | Replace `mistralChat*` with `apicompat.Chat*` (`apicompat/types.go:824-897`) | **REJECT** | `apicompat.Chat*` breaks Mistral wire format (`Prefix`, non-omitempty `Content`) and tolerant inbound parsing (object-valued `Arguments`, non-string `ID`/`Description`, non-bool `Strict`, non-int `Index`, malformed `ToolCalls`, non-string `Reasoning`). Keep our 3 thin wire structs. |
| B5a | Inline `mistralResumeCandidate` (`mistral_acp.go:373-416`) | **APPROVE** | Single caller (`buildMistralACPTurn`), 0 test refs. Inline as 4 local vars + `resetResume` closure (~20 lines vs 44 lines). |
| B5b | Fold `acpResume` (`mistral_acp_runtime.go:99`) onto `acpTurn` | **APPROVE** | Fold `resumePrefix string`, `resumeCalls []acpToolCall`, `resumeResults map[string]json.RawMessage` onto `acpTurn`; drop duplicate `fullHash` (always `turn.prefixHash`). Update `test_mistral_acp_runtime_test.go:357` to set `second.prefixHash = "prefix-2"`. |
| B5c | `acpParked` (`mistral_acp_runtime.go:193`) lock check | **MODIFY** | Delete `acpParked` struct by keeping `parkedPrefix string` + `parkedCalls []acpToolCall` directly on `acpWorker` under `m.mu` and reading immutable `sess.accountID` + `sess.configHash` in `resumeMatches`. **NEVER** read `sess.prefixHash` or `sess.frozenBatch` under `m.mu`. |
| B6.1 | `acpModelCard` (`mistral_acp_runtime.go:71`) | **REJECT** | Keep 4-line value struct (16 bytes, zero pointers). Replacing with `UpstreamModelMetadata` retains unrelated maps/strings on `acpWorker.models` and duplicates nil/`slices.Contains` checks. Minor cleanup: drop unused `known bool` param on `mistralModelCard`. |
| B6.2 | `acpTurn` + `acpStep` (`mistral_acp_runtime.go:78, 372`) | **MODIFY / CUT FURTHER** | Keep BOTH `acpTurn` (absorbing `acpResume`) and `acpStep` (`step` MUST keep per-HTTP-request `account`, `targetURL`, `apiKey`, `headers` for resumed turns). **CUT FURTHER**: remove `request acpTurn` field from `acpSession` — store only immutable `model`, `accountID`, `configHash` on `acpSession`, pass `request` to `startColdStep`, and replace 5 `len(s.request.tools) > 0` checks with `len(s.mcpTools) > 0`. |
| B6.3 | `acpTurnResult` + `acpAttempt` (`mistral_acp_runtime.go:106, 118`) | **APPROVE** | Keep BOTH structs (required for multi-attempt usage sum, intermediate Ops events, and `mistralACPErrorResponse`). Drop redundant `acpAttempt.UpstreamModel` and `acpTurnResult.model` (store `upstreamModel` on `mistralRequestState` at `mistral_acp.go:775`; shrinks `beginEgress` from 4 returns to 3). |
| B6.4 | `acpWorker` duplicate fields (`mistral_acp_runtime.go:200-234`) | **APPROVE** | Merge `session` + `activeSess` into single `session atomic.Pointer[acpSession]` (fix post-unlock read at `L1568`); replace `retireOverflow` with `manager *mistralACPManager` initialized inside `launchACPWorker` BEFORE spawning `w.read()` (fixes `L489-495` init-after-spawn race); drop `url` (derive `m.url + "/w/" + worker.cap`). |
| B6.5 | `acpSession.mcpPrefix` + `acpUpdate.client` (`mistral_acp_runtime.go:303, 333`) | **APPROVE** | Drop `mcpPrefix` (derive `"mcp_" + s.mcpAlias + "."` at `L2139`, use local `group + "."` in `initMCPState`). Drop `acpUpdate.client` (100% identical to `update.text != ""`). **Bonus**: map `kind` to `"text"`/`"reasoning"` in `parseACPSessionUpdate` to remove per-chunk map allocation in `runTurn:1413`. |
| B6.6 | `acpTapReader.account` (`mistral_acp_egress.go:241`) | **APPROVE** | Drop `account` field; use `t.step.account` at `L305`. Keep `acpTapReader` per A9. |
| B6.7 | `mistralEventSink` (`mistral_acp.go:582`) | **CUT FURTHER** | Not only is `started` redundant (`state` is never nil — `mistral_acp.go:762` already dereferences `state.started`), **9 of 14 fields** literally copy local vars of `forwardViaMistralACP`, its sole caller (0 test refs). Inline into `forwardViaMistralACP` to delete the entire 14-field closure-struct + 4 methods (or at minimum drop `started` + dead `s.state != nil` checks). |
| B6.8 | `mistralRuntime` (`mistral_acp.go:42`) | **APPROVE** | Keep as-is: required by A7 (1 field on `OpenAIGatewayService`), all 6 fields have distinct lifecycle roles, and `test_mistral_service_test.go:314` sets `svc.mistral.manager`. |

### Group C & Local Structs — Missed Over-Wrapping Audit

| Item | Target (`file:line`) | Verdict | Exact Reason & Action |
|---|---|---|---|
| C-extra.1 | `mistralEventSink` (`mistral_acp.go:582`) | **CUT FURTHER** | See B6.7 above — delete 14-field closure-struct by inlining into `forwardViaMistralACP`. |
| C-extra.2 | `acpSession.request` (`mistral_acp_runtime.go:308`) | **CUT FURTHER** | See B6.2 above — replace 20-field embedded `acpTurn` with 3 immutable fields (`model`, `accountID`, `configHash`) + pass `request` to `startColdStep`. |
| C-extra.3 | Local `pendingTurn` (`mistral_http.go:572`) | **CUT FURTHER** | Replace with 2 local vars (`pendingOrder []string`, `pendingByRaw map[string]string`); deleting `rawID` from `pendingByRaw` on observe eliminates the `observed map[string]bool` allocation per assistant turn. |
| C-keep | All other Group C structs (`mistralACPManager`, `acpWorker`, `acpSession`, `acpStep`, `acpChild`, `acpCommand`, `acpBoundedBuf`, `acpRPC`, `acpRPCError`, `acpRPCResult`, `acpWrite`, `acpPendingCall`, `acpUpdate`, `acpToolDef`, `acpToolCall`, `acpTapReader`, `mistralCCResponseNormalizer`, `mistralChatResponsesBody`, `mistralACPBody`, `mistralRequestState`, 2 context keys, `mistralUpstreamError`, `MistralQuotaSnapshot`, TS `MistralWindow`/`MistralTier`) | **APPROVE (KEEP)** | Audited individually: each represents an authentic concurrency boundary, `io.ReadCloser`, channel message, wire/protocol schema, cross-package DTO, or A7/A9/strict-TS contract. Cutting any would introduce parameter soup, races, or regressions. |

---

## Final Recommended Target Type Inventory (Patch-by-Patch)

### Top-Level Go Structs: `52 -> 35` (`33` non-empty + `2` zero-size context keys)

| Patch / File | Kept Top-Level Structs | Cut Top-Level Structs |
|---|---|---|
| `0001` `mistral.go` | `mistralRequestState` (slimmed: `-sealed`, `+upstreamModel`), `mistralRequestStateKey`, `openAIUpstreamRetryKey`, `mistralClientInputError`, `mistralUpstreamError` **(5)** | `mistralLaneState` **(-1)** |
| `0002` `mistral_acp_install.go` | `acpArchSpec`, `acpChild`, `acpCommand`, `acpBoundedBuf` (renamed from `acpBoundedOutput`) **(4)** | `acpChildSpec`, `mistralACPInstaller` **(-2)** |
| `0003` `mistral_acp_egress.go` | `acpTapReader` (slimmed: `-account`) **(1)** | *(none)* |
| `0003` `mistral_acp_mcp.go` | `acpToolDef`, `acpToolCall`, `acpPendingCall` **(3)** | `acpToolResult` **(-1)** |
| `0003` `mistral_acp_runtime.go` | `acpModelCard`, `acpTurn` (+resume fields), `acpAttempt` (`-UpstreamModel`), `acpTurnResult` (`-model`), `mistralACPManager` (`-beforeParkPublish`, `-drainTimeout`), `acpRPC` (+outbound), `acpRPCError`, `acpWrite`, `acpWorker` (`session atomic.Pointer`, `+manager`, `+parkedPrefix/Calls`, `-activeSess`, `-retireOverflow`, `-url`), `acpRPCResult` (+`beforePublish`), `acpUpdate` (`-client`), `acpSession` (`-request`, `-mcpPrefix`, `+model/accountID/configHash`, +inlined usage fields), `acpStep` **(13)** | `acpResume`, `acpOutbound`, `acpParked`, `acpStderrTail`, `acpUsageMark`, `acpPendingRPC`, `acpCleanupClaim`, `acpAcquire` **(-8)** |
| `0004` `mistral_acp.go` | `mistralRuntime`, `mistralACPBody` **(2)** | `mistralResumeCandidate`, `mistralEventSink` **(-2)** |
| `0004` `mistral_http.go` | `mistralChatMessage` (+wire), `mistralChatTool`, `mistralChatToolCall`, `mistralChatRequest` (5 fields), `mistralCCResponseNormalizer`, `mistralChatResponsesBody` **(6)** | `mistralWireMessage`, `mistralToolIDs` **(-2)** |
| `0005` `mistral_usage.go` | `MistralQuotaSnapshot` **(1)** | `mistralBudgetDetail` *(demoted to local)* **(-1)** |
| **Total Top-Level Go Structs** | **35** *(36 if `mistralEventSink` kept slimmed)* | **-17** *(from 52)* |

### Local Go Structs (`5 -> 4`), Other Go Types (`9 -> 7`), TS Types (`2 -> 2`)

- **Local Go Structs (4 kept)**: `historyEntry` (`mistral_acp.go`), `nameEntry` (`mistral_acp_mcp.go`), `observation` (`mistral_usage.go`), `budgetDetail` (`mistral_usage.go`, demoted from top-level). **Cut (2)**: `toolHash` (`mistral_acp.go`), `pendingTurn` (`mistral_http.go`).
- **Other Top-Level Go Types (7 kept)**: `mistralLane` (`mistral.go`), `acpRoundTripper` (`mistral_acp_egress.go`), `acpWorkerState`, `acpStepPhase`, `acpEmitFunc` (`mistral_acp_runtime.go`), `mistralPart` (`mistral_http.go`), `mistralQuotaRepository` (`mistral_usage.go`, merged from 2 interfaces). **Cut (2)**: `acpAcquireKind`, `mistralQuotaResetRepository`.
- **Frontend TS Types (2 kept)**: `MistralWindow`, `MistralTier` (`MistralQuotaCell.vue`).

---

## Mandatory Constraints Before Implementation

1. **Preserve 3-lock non-nesting (`m.mu`, `w.mu`, `s.mu`)**:
   - Keep `parkedPrefix` and `parkedCalls` on `acpWorker` under `m.mu` — NEVER access `s.prefixHash` or `s.frozenBatch` under `m.mu`.
   - Capture `sess := worker.session.Load()` BEFORE `m.mu.Unlock()` in `acquireTurn` (`acpAcquireResume`).
   - Initialize `worker.manager`, `worker.token`, `worker.cap`, `worker.stderr` (`limit: 4096, tail: true`) inside `launchACPWorker` BEFORE spawning `w.read()` / writer / wait goroutines.
2. **Preserve Mistral Wire & Tolerant Inbound Parsing**:
   - Merged `mistralChatMessage`: `ToolCalls json.RawMessage` with `json:"tool_calls,omitempty"`, `Content json.RawMessage` WITHOUT `omitempty`, `ReasoningContent`/`Reasoning` WITH `omitempty` (always nil on outbound).
   - Do NOT replace `mistralChat*` with `apicompat.Chat*`.
   - Do NOT replace `mistralClientInputError` with sentinel `%w`.
   - Do NOT replace `queryMistralQuota`'s `var budget struct` with `map[string]*struct{...}`.
3. **Preserve `acpBoundedBuf` initialization**: Both callers MUST set explicit `limit` (`64 << 10` head in `smokeACPRuntime`; `4096` tail in `launchACPWorker`).
4. **Preserve Patch Boundaries & Cross-OS Build**:
   - Keep `acpBoundedBuf` in `0002` (`mistral_acp_install.go`) so `0003` reuses it cleanly.
   - Update `startACPChild` signature identically in `mistral_acp_proc_unix.go` AND `mistral_acp_proc_windows.go`, and verify with `GOOS=windows go vet ./...`.
5. **Required Test Updates (Only 2 Test Files)**:
   - `tests/test_mistral_acp_runtime_test.go`: `acpOutbound` -> `acpRPC`, `second.resume` -> flat resume fields + `second.prefixHash = "prefix-2"`, `(&mistralACPInstaller{...}).ensure` -> `ensureACPRuntime(ctx, root)`.
   - `tests/test_mistral_service_test.go`: `mistralLaneState(now)` -> `mistralLane(now)` (3 lines), `mistralModelCard(meta)` (2 lines).
   - `tests/test_account_repo_mistral_quota_test.go`, `tests/test_mistral_handler_test.go`, `tests/test_mistral_account_ui.test.ts`: zero changes required.
6. **Verification Gates After Implementation**:
   - `go test -race -tags=unit` on all Mistral & upstream affected packages, `GOOS=windows go vet ./...`, standalone + 5-plugin `git apply --binary`, 0 CJK comments gate (A3), `gofmt -d` = 0.

---

## Related Specs

- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/v5-plan-amendments.md` — Authoritative Amendments A1–A12 (especially A2, A4, A7, A9).
- `.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/user-slimdown-ledger.md` — User slimdown ledger (Item #4 calls out `mistralLaneState`; Item #6/#8 define native service & unified error/JSON rules).
- `.trellis/spec/backend/quality-guidelines.md` — `NO BREAKING CHANGES TOWARDS Sub2API` contract.
- `.trellis/spec/frontend/type-safety.md` — Strict TS narrowing requirements backing `MistralWindow`/`MistralTier`.

## Caveats / Not Found

- All 6 patches (`0001..0006`), all applied files in `<tmp>/.sub2api-v5-build-tmp/wt`, upstream `apicompat/types.go`, and all 5 plugin test suites were inspected directly. No unverified assumptions remain; only runtime verification (`go test -race`, `GOOS=windows go vet`) remains for the implementation phase.
