# Research: ACP `session/update` content parse failure (live 502s at 04:49:42 and 05:20:54)

- **Query**: Audit the live `json: cannot unmarshal array into Go struct field .content of type struct { Text string "json:\"text\"" }` failure in `vibe_acp` mode. Find the decode site, the triggering event, why tests and the local E2E did not catch it, the minimal non-redundant fix and regression test, a same-class sweep, and re-check M-LIVE-1 / M-LIVE-3(a) with the live data.
- **Scope**: Mixed, strictly read-only, no network. Sources: `plugins/sub2api-mistral-provider/patches/0003`, `0004`, `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go`, task research, scratch `live-remote-sub2api-diagnostics.md`, `t3h8-live-mistral-custom-transcript.txt`, `live-v0229-fix-report.md`, `ref-repos/{dsh,pi}/acp-runtime.js`.
- **Date**: 2026-12-13

Abbreviations: `P3` = `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`, `P4` = `.../patches/0004-gateway-forwarding.patch`, `RT` = `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go`, `S` = `~/.gemini/antigravity-cli/brain/3683682f-.../scratch/`.

## Verdict

| Item | Result | Confidence |
|---|---|---|
| Decode site | `parseACPSessionUpdate`, `P3:1820-1831` | High |
| Root cause | The update struct types `content` as one object for **all** kinds (`P3:1824-1826`), and it decodes before it branches on the kind (`P3:1829` then `P3:1838`). An array `content` fails the whole decode. `P3:1758-1761` then calls `w.closeTransport(err)`. | High |
| Which kinds carry an array `content` | Only `tool_call` and `tool_call_update` (ACP `ToolCallContent[]`). Chunk kinds carry one `ContentBlock` object. | High for the Go error shape, Medium for the schema claim (see Caveats) |
| Kinds the plugin consumes | `agent_message_chunk`, `agent_thought_chunk` (text), `usage_update` (`_meta`), and `toolCallId`/`title` from any kind (`P3:1835-1836`, `P3:1858-1863`) | High |
| Exact producing tool and status | Not determinable from the available evidence. "Any failed `run_typescript`" is **contradicted** by the 05:01:49 turn (see Q2). | — |
| Fix | Type `content` as `json.RawMessage` and read `text` only in the two chunk cases. Net **-4** lines, 0 new types, 0 new helpers, +1 import. | High |

---

## Q1. Decode site and update kinds

### Decode site (confirmed)

`P3:1812-1851`:

```go
var update struct {
    Kind       string `json:"sessionUpdate"`
    ToolCallID string `json:"toolCallId"`
    Title      string `json:"title"`
    Content    struct {
        Text string `json:"text"`
    } `json:"content"`
    Meta json.RawMessage `json:"_meta"`
}
if err := json.Unmarshal(notification.RawUpdate, &update); err != nil {
    return acpUpdate{}, err          // P3:1829-1831
}
...
switch update.Kind {                 // P3:1838
case "agent_message_chunk": ...      // uses update.Content.Text
case "agent_thought_chunk": ...      // uses update.Content.Text
case "usage_update": ...             // uses update.Meta
}
```

Caller `P3:1757-1762`:

```go
} else if message.Method == "session/update" {
    update, err := parseACPSessionUpdate(message.Params)
    if err != nil {
        w.closeTransport(err)
        return
    }
```

The Go message `... Go struct field .content of type struct { Text string ... }` names the anonymous struct (empty type name, so `.content`). The failing field is therefore the **top-level** `update.content`, not a nested field.

### Error propagation to the client (confirmed)

1. `closeTransport(err)` (`P3:1436-1453`) fails every pending RPC with `err`. This includes `sess.prompt` (registered at `P3:2534`). It then calls `w.cancel()`. The watchdog at `P3:1405-1415` kills the `vibe-acp` process.
2. `runTurn` wakes on `<-sess.prompt.done` and returns `sess.prompt.err` (`P3:2200-2206`).
3. `forwardViaMistralACP` logs `Mistral ACP turn failed` and closes the pipe with `mistralSafeTurnError(account, turnErr)` (`P4:781-786`). `mistralSafeTurnError` only redacts secrets, so the Go text stays (`P4:910-920`).
4. Upstream `recordOpenAIRawStreamTruncation` wraps it as `Upstream Chat Completions stream ended before any terminal chunk: ...` (`S/live-remote-sub2api-diagnostics.md:155-159`). The client sees `Upstream response stream was interrupted` (`S/t3h8-...transcript.txt:372`).

### Which kinds can carry `content` as an array

| `sessionUpdate` kind | `content` shape (ACP schema) | Consumed by plugin? |
|---|---|---|
| `agent_message_chunk` | one `ContentBlock` object | Yes, `text` |
| `agent_thought_chunk` | one `ContentBlock` object | Yes, `text` |
| `user_message_chunk` | one `ContentBlock` object | No |
| `tool_call` | `ToolCallContent[]` (optional) | Only `toolCallId`, `title` |
| `tool_call_update` | `ToolCallContent[]` or null (optional) | Only `toolCallId`, `title` |
| `plan` | no `content` (`entries[]`) | No |
| `available_commands_update`, `current_mode_update`, `config_option_update`, `session_info_update` | no `content` | No |
| `usage_update` | no `content` (`used`, `size`, `_meta`) | Yes, `_meta` (real frame: `S/acp-parity-and-perf-report.md:1372-1386`) |

Local corroboration:
- Task research lists `tool_call` / `tool_call_update` as Vibe's tool activity notifications (`.trellis/tasks/12-02-mistral-vibe-acp-plugin/research/mistral-acp-protocol-and-gateway.md:62-67`).
- The two reference bridges that this design ported from read chunk text with a shape check, `update.content?.type === 'text'` (`S/ref-repos/dsh/acp-runtime.js:1166`, `S/ref-repos/pi/acp-runtime.js:1225`). An array has no `.type`, so they skip it. The Go port replaced this shape check with a typed struct that rejects arrays.
- `vibe-full-protocol-v320.md` does **not** document `session/update` content shapes. It is an HTTP/network inventory. No other task research file has the ACP tool-call content schema.

---

## Q2. Why tests and the local live E2E did not catch it, and the trigger

### Unit tests

- The fake agent sends only `agent_message_chunk` with an object `content` (`RT:192-194`) and `usage_update` (`RT:259`). It never sends `tool_call` or `tool_call_update`. No test sends `agent_thought_chunk` either (`rg sessionUpdate RT` gives only lines 193 and 259).
- The fake MCP path (`RT:212-224`) calls `tools/call` directly. It does not simulate Vibe's ACP tool notifications.
- No unit test calls `parseACPSessionUpdate` directly.

### Local live dual-mode E2E

- `S/live-v0229-fix-report.md:3-12`: the E2E was one single-shot 128k SVG generation per mode. All ACP turns had `attempts: 1`, `stop_reason: end_turn`, and no client tools. The text-only turn emits no `tool_call*` notifications, so the failing branch never ran.

### Which real event triggers it

Facts:
1. The failing frame is a `session/update` whose top-level `content` is a JSON array (Go error shape). By the schema, this is a `tool_call` or `tool_call_update`. These events only occur when Vibe runs a tool inside the turn (`run_typescript`, `search_tool_functions`, or an MCP tool that `run_typescript` calls).
2. Most tool-using turns did **not** fail (106 successes, 2 failures, `S/live-remote-sub2api-diagnostics.md:55-56`). So the normal `tool_call` that starts `run_typescript` and parks on an MCP call does not carry an array `content`.
3. **Counter-evidence to "a failed `run_typescript` triggers it"**: the 05:01:49 turn has visible model text "模板字符串中的反引号转义出错了…改用…heredoc" (`t3h8:16`). It then has a second Thought block (`t3h8:15`, `:18`) and 3 physical attempts (`163K` input + `321K` cache read, `t3h8:22`; `S/live-remote-sub2api-diagnostics.md:114`). The turn **completed**. A backtick-type `run_typescript` failure inside a turn therefore did not produce an array-`content` frame. One possible explanation (not verified): the bad arguments failed before tool dispatch, so Vibe did not send an ACP tool result event.
4. 05:20:54 failure (`t3h8:366-372`): "Thought for 27s" → text → "Thought for 1s" → interrupted. The second Thought block shows that an internal tool round finished without parking and that the next upstream attempt had started. Notifications are read in order (`P3:1749-1768`), so the failing frame arrived **after** the second attempt started streaming. This fits a tool event from the second round (for example a `tool_call_update` that reports a completed or failed tool with result blocks) better than one from the first round. The transcript does not show which tool it was. Internal Vibe tool calls are not visible to the client.

Candidate producers, ranked by fit (none is proven):
- (a) A `tool_call_update` with `status` completed or failed that has result `content` blocks for a tool that returns at once. Examples: `run_typescript` code that finishes without a pending MCP call, a runtime throw, an MCP call that returns at once (`acpMCPSingleCallRejected` / `acpMCPMissingToolResult` at `P3:379-380`, `-32602`/`-32600` errors at `P3:782-803`), or `search_tool_functions`.
- (b) A `tool_call` for a tool that Vibe reports with preview content.
- Evidence that would decide it: the raw `vibe-acp` stdout frame (for example, log the `sessionUpdate` value when the decode fails), or the Vibe 3.2.0 `vibe/acp` source that builds `ToolCallProgress.content` (pinned commit `4f1f29b`, not available offline).

The fix below does not depend on which tool produced the frame.

---

## Q3. Structure and the minimal fix

### Is failing the turn on one undecodable notification a flaw?

- The update decode is **wider than what the plugin consumes**. It type-checks `content` for every kind, but only two kinds read it. For tool kinds, a valid ACP frame is treated as a fatal error.
- The decode error cannot mean "malformed JSON". `notification.RawUpdate` is a `json.RawMessage` that the outer decode at `P3:1817` already checked as valid JSON. The inner error can only mean "shape differs from the plugin's view".
- Fail-closed paths for truly malformed frames stay in place after the fix:
  - an invalid JSON-RPC envelope → `break` → `closeTransport(errACPWorkerStopped)` (`P3:1751-1752`, `:1787`)
  - a bad response id (`P3:1770-1771`)
  - a notification without `sessionId` (`P3:1817-1818`)
  - a non-string `sessionUpdate` / `toolCallId` / `title`, or an `update` that is not an object (still a decode error after the fix).
- A side effect of the current path: one bad frame kills the whole `vibe-acp` process (`P3:1452`, `:1405-1415`). The next request must spawn and initialize a new worker.

### Final fix (P3, `mistral_acp_runtime.go`)

The downstream filters already drop updates that have empty text: `applyUpdate` buffers only when `update.text != ""` (`P3:1892`), `installID` does the same (`P3:1944`), and the drain skips `text == "" || kind == ""` (`P3:2135`). So the `!= ""` checks in the parser are stacked guards, and the fix removes them.

```diff
@@ imports (P3:858)
 	"github.com/Wei-Shaw/sub2api/internal/pkg/logger"
+	"github.com/tidwall/gjson"
 )
@@ parseACPSessionUpdate (P3:1820-1846)
 	var update struct {
-		Kind       string `json:"sessionUpdate"`
-		ToolCallID string `json:"toolCallId"`
-		Title      string `json:"title"`
-		Content    struct {
-			Text string `json:"text"`
-		} `json:"content"`
-		Meta json.RawMessage `json:"_meta"`
+		Kind       string          `json:"sessionUpdate"`
+		ToolCallID string          `json:"toolCallId"`
+		Title      string          `json:"title"`
+		Content    json.RawMessage `json:"content"`
+		Meta       json.RawMessage `json:"_meta"`
 	}
@@
 	switch update.Kind {
+	// Only chunk updates send one text block. Tool updates send a content array.
 	case "agent_message_chunk":
-		if update.Content.Text != "" {
-			parsed.kind, parsed.text = "text", update.Content.Text
-		}
+		parsed.kind, parsed.text = "text", gjson.GetBytes(update.Content, "text").String()
 	case "agent_thought_chunk":
-		if update.Content.Text != "" {
-			parsed.kind, parsed.text = "reasoning", update.Content.Text
-		}
+		parsed.kind, parsed.text = "reasoning", gjson.GetBytes(update.Content, "text").String()
 	case "usage_update":
```

- Net lines: struct -2 (5 replace 7; gofmt realigns the 3 unchanged fields), switch -4, import +1, comment +1 → **net -4** (-5 without the comment). Adjust the new-file hunk header `@@ -0,0 +1,2111 @@` (`P3:831`) to match.
- New types: 0. New helpers: 0. `gjson` is already a dependency of the same package (`P3:88` egress file; `P4` uses `gjson.GetBytes` at `:889`, `:893`). Only this file's import list changes.
- No Sub2API-facing change: same `acpUpdate` fields, same events, same errors for envelope and session faults.
- `gjson.GetBytes(array, "text")` returns empty, so arrays, nulls, and missing values give empty text. The downstream filters drop these.
- Stdlib alternative (no import, net about 0): keep `Content json.RawMessage`, add `var chunk struct{ Text string \`json:"text"\` }` and `_ = json.Unmarshal(update.Content, &chunk)` before the switch, then use `chunk.Text`. This decodes `content` for every kind and drops the error, so the `gjson` form is cleaner.
- Rejected: decoding `sessionUpdate` first and then decoding again per kind. That means two decodes per frame and more lines for the same effect.

### Regression test (RT)

1. Fake agent, +2 lines in `mistralFakePrompt` before `client := ...` (`RT:211`). Every existing lifecycle and MCP test then sends an array-`content` tool update in each prompt. Before the fix all these tests fail (RED). After the fix they pass and still assert the streamed text.

```go
	// Vibe sends tool updates with a content array. They must not stop the turn.
	update(map[string]any{"sessionUpdate": "tool_call_update", "toolCallId": "t1", "status": "failed", "content": []any{map[string]any{"type": "content", "content": map[string]string{"type": "text", "text": "SyntaxError"}}}})
```

2. A table unit test for the parser. This covers the thought path, which no test covers now (about +12 lines):

```go
func TestParseACPSessionUpdateContentShapes(t *testing.T) {
	for raw, want := range map[string][2]string{
		`{"sessionUpdate":"agent_message_chunk","content":{"type":"text","text":"hi"}}`:                                      {"text", "hi"},
		`{"sessionUpdate":"agent_thought_chunk","content":{"type":"text","text":"hm"}}`:                                      {"reasoning", "hm"},
		`{"sessionUpdate":"tool_call_update","toolCallId":"t1","content":[{"type":"content","content":{"type":"text","text":"x"}}]}`: {"", ""},
	} {
		update, err := parseACPSessionUpdate(json.RawMessage(`{"sessionId":"s","update":` + raw + `}`))
		require.NoError(t, err)
		require.Equal(t, want, [2]string{update.kind, update.text})
	}
}
```

---

## Q4. Same-class sweep (rigid ACP decodes in P3 / P4)

`rawInput`, `rawOutput`, `locations`, `kind`, `status`, and `content` of `tool_call*` are **not decoded anywhere**, so they carry no risk. The table lists every JSON decode that touches ACP, MCP, or Vibe egress data.

| # | Site | Rigid type | Protocol allows | Failure effect | Risk |
|---|---|---|---|---|---|
| 1 | `P3:1824-1826` update `content` | object `{text}` | object (chunks) or array (`tool_call*`) | Whole turn fails and the worker is killed | **High (the live bug)** |
| 2 | `P3:1821-1823` `sessionUpdate`, `toolCallId`, `title` | `string` | string; `title` may be null on `tool_call_update` / `session_info_update` (null decodes to "") | Turn fails only on a schema violation | Low |
| 3 | `P3:1858-1863` `toolCalls[id] = update.toolName` | writes always | `tool_call_update` usually omits `title` | A status-only update overwrites the title from `tool_call` with "". `answerCallback` then falls back to the id (`P3:2883`), and the permission is refused (`P3:2885-2895`) if the permission request has no `title` and the update came first. No turn crash. | Low-Medium (depends on Vibe event order, not verified) |
| 4 | `P3:1794-1803` `parseACPUsage` | `int` fields | ints (real frame `S/acp-parity-and-perf-report.md:1374-1386`) | On a float, decode fails softly. Usage from that frame is lost. No crash. | Low |
| 5 | `P3:2171-2177` prompt result | `stopReason string`, `usage RawMessage` | string enum; usage object | Turn fails only if `stopReason` is not a string. A null result decodes without error. | Low |
| 6 | `P3:2477-2482` `session/new` result | `sessionId string` | string | Setup fails on a violation | Low |
| 7 | `P3:2870-2878` `session/request_permission` | `toolCall{title,toolCallId string}`, `options[]{kind,optionId string}` | `toolCall` is a `ToolCallUpdate` (may hold `content[]`, `rawInput`, `locations`, which are not decoded and so ignored) | On a decode failure the reply is `-32601`. The tool is refused, the turn continues. | Low |
| 8 | `P3:1750-1752`, `:986-999` JSON-RPC envelope | `error.code int`, `method string` | JSON-RPC 2.0 integer code | `break` → worker killed (correct fail-closed) | Low |
| 9 | `P3:1769-1771` response id → `uint64` | number | echo of the plugin's own numeric ids | Worker killed | Low |
| 10 | `P3:2730-2733` `_session/delete` error data | `details string` | free-form `data` | Error ignored (`_ =`). Only "session not found" detection degrades. | Low |
| 11 | `P3:751`, `:777-784` MCP `tools/call` | `name string`, `arguments RawMessage` | MCP spec | `-32602` to Vibe, no crash | Low |
| 12 | `P3:2908-2924` `observeACPChunk` (Mistral SSE) | `finish_reason string`, usage `int` | null and ints are valid | Soft fail. Usage of that chunk is lost; `sealStep` falls back to the ACP cumulative path (`P3:2050-2053`). | Low |
| 13 | `P3:682-691` `acpToolReply` (client tool result → MCP) | JSON string | OpenAI tool `content` may be an array of parts | No error. An array result goes to the model as its raw JSON text (`text = string(content)`). | Low-Medium (soft; quality only; same union class) |
| 14 | `P3:2510-2511` prompt blocks | `{Type,Text string}` | plugin-built data | Error ignored | None |

P4 decodes (`P4:460`, `:484`, `:1142-1172`, `:1289`, `:1311`, `:1533`, `:1601`, `:1978-2043`, `:2106`, `:2217`) parse client OpenAI requests or the `vibe_http` HTTP lane. They do not parse ACP frames, so they are outside this ACP class. Client input faults become 400 replies (`P4:665`).

---

## Q5. Re-check of related conclusions with the live data

### M-LIVE-1 (client `usage` = sum of physical attempts)

- Live data confirms the code path. Client status lines equal the server per-minute `token_consumed` within <0.2% for 7 multi-attempt turns (`S/live-remote-sub2api-diagnostics.md:111-123`). `sealStep` sums 2xx attempts (`P3:2031-2049`). `forwardViaMistralACP` sends the sum to the client (`P4:790-797`). `finalizeMistralForward` writes the same sum to usage logs (`P4:947-949`).
- **Billing by sum: still correct.** Each physical attempt is a separate upstream `/v1/chat/completions` call that Mistral bills on its full prompt. The sum keeps the per-attempt input / cache-read split. Partial usage from the failed requests is also billed: the error rows share `client_request_id` with success rows (`S/live-remote-sub2api-diagnostics.md:56`; `P4:939-942`).
- **Client-side fix still right.** The fix in `fix-plan-structural-audit.md` M-LIVE-1 (pick the last measured 2xx attempt inline at `P4:790-797`, net +8, no helper) still applies. New supporting evidence: right after the 516K summed turn (05:01:49), `omp` ran compaction `Snapcompacted · 516K→68K` (`t3h8:22-26`), although the real context was about 161K per attempt. Summed client usage caused that compaction.

### Does a failed `run_typescript` or the parse failure add physical attempts?

- **Failed or non-parking `run_typescript` (any internal tool round that does not freeze an MCP batch): yes.** Vibe feeds the result back and makes another upstream call in the same prompt. Each call passes `admitAttempt` (up to 6 with tools, `P3:2814-2817`). Each one is summed into client usage and billing and adds another Thought block. Live example: the 05:01:49 turn (backtick error text at `t3h8:16`, two Thought blocks, 3 attempts, 516K summed).
- **The parse failure itself: no extra attempts inside that request.** The turn ends at the failing frame. Attempts measured before it stay billed (`P4:939-949`). Indirect costs:
  - The worker process is killed (`P3:1452`, `:1405-1415`), so the next request needs a new spawn and `initialize` (`P3:1234-1273`).
  - A client retry is a new cold request with the full history.
  - In `t3h8`, `omp` did not retry by itself ("Dismissed when you send your next message", `t3h8:372-373`).

### 95/106 cold-start TTFT and M-LIVE-3(a)

- **M-LIVE-3(a) is sufficient on its own.** `resumeMatches` needs exact equality of parked call IDs (`call_<12hex>_<n>`, `P3:538`, `:807`) with the request's tool-call IDs (`P3:1558-1561`). `omp` rewrites them to 9 chars (verified earlier in `fix-plan-structural-audit.md` M-LIVE-3(a)). So every `omp` tool continuation misses resume.
- Other resume blockers visible in code (each one also causes a miss when it applies; not verified against live `omp` request bodies):
  1. `configHash` includes `turn.system` and `turn.maxOutputTokens` (`P4:522-523`). Any change per request in the `omp` system prompt or in `max_tokens` causes a miss.
  2. `resumePrefix` must equal the previous request's full canonical history hash (`P4:339-351`, `:425-431`; `P3:1552`). Any history rewrite causes a miss. Example: the compaction at `t3h8:24`.
  3. Park TTL is 30 s (`P3:865`, `:2676`). Client tool time plus request preparation must stay under it.
  4. All parked calls must be answered in one request (`P4:429` `resumeCount == len(resumeCalls)`; `P3:1555`).
  5. A parse failure like this one kills the worker. A parked session on that worker is gone.
- TTFT alone cannot separate "warm idle worker + new session" from "true resume". The 11 fast-TTFT turns with 0 or 14K cache read (`S/live-remote-sub2api-diagnostics.md:132-140`) fit idle-worker reuse without resume.

---

## Files Found

| File Path | Description |
|---|---|
| `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch:1746-1851` | Read loop, `parseACPUsage`, `parseACPSessionUpdate` (bug site) |
| `.../0003-runtime-session.patch:1436-1453`, `:1405-1415` | `closeTransport` and worker kill |
| `.../0003-runtime-session.patch:1853-1903`, `:2125-2146` | Metadata record, buffering, drain filters (empty text dropped) |
| `.../0003-runtime-session.patch:2026-2071`, `:2804-2833` | `sealStep` usage sum, `admitAttempt` limits |
| `.../0003-runtime-session.patch:1543-1564`, `:865` | `resumeMatches`, park TTL |
| `.../0003-runtime-session.patch:2866-2903` | Permission callback and `toolCalls` use |
| `.../0004-gateway-forwarding.patch:296-437`, `:512-526` | Resume prefix and calls, `mistralACPConfigHash` |
| `.../0004-gateway-forwarding.patch:720-838`, `:910-960` | Emit, error path, `finalizeMistralForward` |
| `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go:188-261` | Fake agent (no `tool_call*`, no thought chunk) |
| `S/live-remote-sub2api-diagnostics.md:111-161` | Live usage sums, error records 30185/30186 |
| `S/t3h8-live-mistral-custom-transcript.txt:12-26`, `:366-373` | 05:01:49 multi-attempt turn and compaction; 05:20:54 failure |
| `S/live-v0229-fix-report.md:3-12` | Local E2E was single-shot, no tools |
| `S/ref-repos/dsh/acp-runtime.js:1166`, `S/ref-repos/pi/acp-runtime.js:1225` | Reference bridges read chunk text with a shape check that tolerates arrays |

## Related Specs

- `.trellis/spec/backend/*` has no rule for ACP `session/update` parsing (`rg session/update .trellis/spec` → no match).

## Caveats / Not Found

- No network was used. The ACP schema shapes (`ToolCall.content: ToolCallContent[]`, `ToolCallUpdate.content: ToolCallContent[] | null`, chunk `content: ContentBlock`) come from ACP protocol knowledge and were **not re-read this session**. They agree with the Go error shape and the reference bridges.
- Vibe 3.2.0 `vibe/acp` source is not on disk, so the exact tool and status that sent the array frame is unknown. The 05:01:49 turn shows that a backtick-type `run_typescript` failure did not trigger it.
- Server zap logs (`Mistral ACP turn failed`, `attempts`) were not readable (`403` on `ops/system-logs`).
- Net-line counts are by hand. No build, gofmt, or test was run.
