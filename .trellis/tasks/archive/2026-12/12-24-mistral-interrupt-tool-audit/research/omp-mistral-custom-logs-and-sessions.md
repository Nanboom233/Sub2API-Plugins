# OMP Mistral custom log and session audit

## Query, scope, and date

Query: Identify recorded interrupt errors and tool-use defects for the local `mistral-custom` provider.

Audit date: 2026-12-24, Asia/Shanghai. The main log snapshot ends at 02:18:28.878, UTC+08:00.
The session scan completed before 02:24:24. Sources remained live during inspection.

The audit read all 1,005 retained OMP JSONL session files, not only files with recent modification times.
It also read 334 application logs, 46 HTTP 400 request records, and 2,640 local tool-output logs.
The audit made no model requests and changed no host service, configuration, code, or test.

## Main findings

1. The session records contain 22 upstream stream interruptions across 11 sessions. Every interrupted turn retains partial thinking.
2. These 22 turns have `stopReason: "error"`. They differ from five explicit user interrupts with `stopReason: "aborted"`.
3. All 17,028 recorded custom-provider tool calls have one matching tool result. Their IDs, names, and argument JSON remain consistent.
4. Seven saved HTTP 400 requests replay thinking through both `content` and `reasoning_content`. All seven report duplicate `ThinkChunk` input.
5. The recent application logs contain seven additional upstream interruptions whose session files are absent from the retained tree.
6. No matching live Sub2API or `vibe-acp` runtime log was found. Historical test output exists in four tool artifacts.

The preferred investigation order is the upstream stream-error path, followed by historical thinking replay compatibility.
The retained evidence does not support a recurring client tool-ID or parallel-call transport defect.

## Inventory and time ranges

`~` means `[HOST_HOME]`. Private endpoint names and credential values are omitted.
The session directory resolves to `[HOST_OMP_SESSIONS]`.

| Source | Scope inspected | Count | Time range or result |
| --- | --- | ---: | --- |
| `[OMP_LOGS]/omp.*.log` | Every retained application log | 334 | 2026-12-20 00:00:04.943 through 2026-12-24 02:18:28.878, UTC+08:00 |
| `[OMP_LOGS]/http-400-requests/*.json` | Every saved request | 46 | Seven custom-provider requests on December 6–7. Other 39 use `commandcode`. |
| `[OMP_SESSIONS]/**/*.jsonl` | Every retained session file | 1,005 | Session starts: 2026-11-05T22:06:59.782Z through 2026-12-23T18:00:58.304Z |
| Same session tree | Files with actual custom-provider assistant messages | 192 | Assistant entries: 2026-12-05T23:37:31.296Z through 2026-12-23T18:06:26.216Z |
| `[OMP_SESSIONS]/**/local/*.log` | All retained `.log` tool artifacts | 2,640 | 210,397,616 bytes. These contain tool output and source excerpts. |
| `[OMP_DIR]/agent/custom-session-files/*` | Every custom session pointer | 215 | All 215 referenced paths are absent. |
| `[OMP_DIR]/agent/models.yml` | Complete provider configuration | 1 | Modified December 24, 01:39 local time |
| `[OMP_DIR]/agent/config.yml` | Complete application settings | 1 | Modified December 24, 01:39 local time |
| `[OMP_DIR]/agent/models.db` | Schema and cached Mistral model rows, read-only SQLite | 1 | Cached policies for OMP 19.5.1, 19.6.1, and 19.7.0 |
| `[OMP_DIR]/debug/` | Directory inventory | 15 files | Only `*.ready` files. Their contents were not read. |
| `~/.pi/agent/` | Configuration/session directory inventory | 6 session files | Legacy October session names. No recent OMP diagnostic source. |
| `/opt/homebrew/bin/omp` | Symlink and executable metadata | 1 | `/opt/homebrew/Cellar/omp/19.7.0/bin/omp`, Mach-O arm64 |

The JSONL scan read 1,850,899,958 bytes. Every nonempty session line parsed as JSON.
The application-log scan read 78,900 nonempty lines. Of these, 78,888 parsed as JSON.
The other 12 lines are `MallocStackLogging` warnings, not Mistral errors.

The [inventory](omp-file-and-failure-inventory.md) identifies target sessions and all failure entries.
The [host service report](local-sub2api-mistral-logs.md) records local server discovery results.

### Target session groups

All paths below start at `[OMP_SESSIONS]/`.

| Directory | Target files |
| --- | ---: |
| `-Code-O-omp-plugins` | 85 |
| `-Code-W-wechat-browser-bridge` | 49 |
| `-Code-S-Sub2API-Plugins` | 34 |
| `-Code-A-agent-speed` | 11 |
| `-Code-A-agy-ccline-src` | 6 |
| `-Code-M-Metrolist` | 5 |
| `--private-tmp--` | 2 |
| Total | 192 |

### Application-log totals

| Local log date | Files |
| --- | ---: |
| 2026-12-20 | 11 |
| 2026-12-21 | 113 |
| 2026-12-22 | 174 |
| 2026-12-24 | 36 |
| Total | 334 |

| JSON log level | Records |
| --- | ---: |
| `debug` | 72,947 |
| `warn` | 5,483 |
| `error` | 281 |
| `info` | 177 |

All 281 `error` records belong to six message classes.
These are separate from the provider-turn warnings below.

| Error-level message | Count |
| --- | ---: |
| `MCP tool load failed` | 143 |
| `ZCode stream failed` | 71 |
| `Fatal error` | 32 |
| `omp-better-tui error` | 27 |
| `RPC output delivery failed` | 4 |
| `Cleanup callback failed` | 4 |

Exactly 379 structured log records name `provider: "mistral-custom"`.
They include 95 proxy resolutions, 216 maintenance records, 23 provider-error warnings, and 45 title-generator records.
All 95 proxy records report `source: "none"`.

## Current provider configuration

The custom provider has one model: `deepseek-v4-1-flash-1017`.
It uses a remote HTTPS endpoint with a private hostname and the `/v1` base path.
The saved request records confirm `POST /v1/chat/completions`.
The API dialect is `openai-completions`. The route does not use the Responses API.

| Setting | Current value |
| --- | --- |
| Authentication | API key configured. `authHeader: true`. Value omitted. |
| Reasoning | `reasoning: true`, `thinking.mode: effort` |
| Available efforts | `low`, `high`, `max` |
| Default effort | `defaultThinkingLevel: max` |
| Input | `text`, `image` |
| Context window | 1,048,576 tokens |
| Maximum output | 128,000 tokens |
| Global compaction threshold | 400,000 tokens |
| Task concurrency | `maxConcurrency: 5`, `autoParallel: "on"` |
| Provider request limit overrides | `maxInFlightRequests: {}` |
| Explicit timeout overrides | None in these two YAML files |
| Explicit retry overrides | None in these two YAML files |

The explicit compatibility flags are:

```yaml
supportsStore: false
supportsDeveloperRole: false
supportsReasoningEffort: true
supportsPromptCacheKey: true
maxTokensField: max_tokens
requiresToolResultName: true
requiresAssistantAfterToolResult: true
requiresThinkingAsText: true
requiresMistralToolIds: true
mistralReasoningContentParts: true
reasoningContentField: reasoning_content
thinkingFormat: openai
neutralizeDeepseekSpecialTokens: true
streamMarkupHealingPattern: dsml
```

The built-in `mistral` cache also contains this model and uses `https://api.mistral.ai/v1`.
Its cached base URL differs from the custom endpoint under all three inspected cache policies.
Its main thinking and Mistral compatibility fields agree with the custom settings.

Current settings cannot establish the settings used by each older request.
The seven December 6–7 request records contain `max_tokens: 64000`, not the current model maximum.

## Session and turn totals

A turn means one persisted assistant message with `provider: "mistral-custom"`.
Model names in user text, tool output, or model-change records do not count as actual provider use.
The 14,332 target turns have distinct entry-ID, message-timestamp, and stop-reason combinations.
No target-only model-change session without a target assistant turn was found.

| Scope | Session files | Assistant turns | `toolUse` | `stop` | `error` | `aborted` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| All retained custom-provider history | 192 | 14,332 | 14,024 | 191 | 85 | 32 |
| Recent log window, from December 20 00:00 UTC+08:00 | 69 | 5,950 | 5,849 | 66 | 16 | 19 |

There are 117 failure or abort entries across 41 target session files.
All target turns use `deepseek-v4-1-flash-1017`.

| Recorded OMP version | Target turns |
| --- | ---: |
| 19.4.1 | 84 |
| 19.4.7 | 5 |
| 19.5.1 | 899 |
| 19.6.1 | 2,434 |
| 19.7.0 | 10,910 |

## Failure taxonomy

| Exact error class | Stop reason | Count | Main evidence |
| --- | --- | ---: | --- |
| `Upstream response stream was interrupted` | `error` | 22 | Partial thinking. No structured tool calls. Zero recorded usage. |
| `OpenAI completions stream closed before a finish_reason was received` | `error` | 1 | Partial thinking and text. Zero recorded usage. |
| `400 Expected at most one leading ThinkChunk, got 2 (type=invalid_request_error)` | `error` | 7 | Seven matching saved HTTP requests. |
| `404 no Route matched with those values (type=server_error)` | `error` | 2 | Empty content, zero usage, first request in two child sessions. |
| `502 Upstream request failed (type=upstream_error)` | `error` | 48 | Empty content. Recorded retry sequences on December 14. |
| `Retry budget exhausted after 10 retries: 502 Upstream request failed (type=upstream_error)` | `error` | 4 | Four terminal retry-budget records. |
| `502 Upstream service temporarily unavailable (type=upstream_error)` | `error` | 1 | Empty content. Matching application warning has HTTP status 502. |
| `Interrupted by user` | `aborted` | 5 | Explicit user-interrupt classification. |
| `Previous OMP process exited before completing the turn.` | `aborted` | 24 | Each is the final message in its retained file. |
| `TTSR matched rule: confirm-before-auth-execution` | `aborted` | 3 | Local rule aborts. Two retain nonzero usage. |
| Total | | 117 | 85 errors plus 32 aborts. |

The seven ThinkChunk messages append an exact `raw-http-request=...` path.
The table groups those paths into one error class. The inventory retains their individual entry locations.

In the recent log window, the sessions contain 15 upstream interruptions and one HTTP 502 error.
They also contain 18 process-exit aborts and one TTSR rule abort.

### Upstream interruptions differ from manual aborts

All 22 upstream interruptions retain `errorMessage: "Upstream response stream was interrupted"`.
All 22 have zero `input`, `output`, `cacheRead`, `cacheWrite`, and `totalTokens` fields.
Their cost fields are also zero. Partial content proves that these zero values do not mean zero model output.

Twelve interrupted turns contain only thinking. Ten contain thinking and text.
Across these turns, the files retain 31 thinking blocks and 12 text blocks.
No interrupted turn contains a structured `toolCall` block.
Fifteen start after a tool result. Seven start after a user-role message.
Some user-role messages are automatic `<hc>` notifications, so this role does not establish a human action.

Elapsed request time ranges from 9.822 to 193.249 seconds. The median is 48.0745 seconds.
These values use the entry completion timestamp minus `message.timestamp`.
The stored `duration` values agree within normal serialization delay.
The spread does not identify one fixed 60-second or 180-second timeout.

For 14 interrupted turns, the next message is another assistant message.
For eight, the next message has the user role.
This shows both automatic continuation and later explicit continuation paths.

The five manual interrupts explicitly use `stopReason: "aborted"` and `errorMessage: "Interrupted by user"`.
Two have empty content. Three retain thinking. All five record zero usage.
The records do not identify whether the user pressed Ctrl+C, Escape, or another stop control.

The 24 process-exit aborts do not establish a user stop or an upstream failure.
Each follows a tool result and ends its retained file.
Twelve have empty content. The other twelve retain text, thinking, or both.
These records cannot identify the process exit signal or its initiator.

### Every retained upstream interruption

Times use UTC. `T` means thinking characters. `X` means text characters.
Every row has zero structured tool calls and zero recorded usage.
The inventory maps each entry ID to its complete session path and line.

| UTC completion time | Entry ID | Line | Seconds | T | X |
| --- | --- | ---: | ---: | ---: | ---: |
| 2026-12-14 11:57:49.162 | `3fc97e30` | 2909 | 38.3 | 6,517 | 0 |
| 2026-12-14 14:07:38.544 | `d6d85d95` | 3674 | 58.7 | 12,269 | 219 |
| 2026-12-16 05:44:29.869 | `167fbf1d` | 12 | 12.3 | 618 | 55 |
| 2026-12-16 05:48:08.427 | `f9e14214` | 109 | 30.5 | 12,362 | 0 |
| 2026-12-16 17:01:01.402 | `80eb5b26` | 294 | 65.9 | 2,884 | 0 |
| 2026-12-16 19:30:33.852 | `50cd4cd5` | 12 | 15.8 | 411 | 32 |
| 2026-12-16 19:37:22.885 | `03b3387b` | 309 | 9.8 | 1,390 | 0 |
| 2026-12-19 18:13:49.176 | `f9434c01` | 434 | 33.6 | 6,499 | 68 |
| 2026-12-19 18:15:04.355 | `19a4966d` | 437 | 47.8 | 7,214 | 63 |
| 2026-12-21 04:45:54.166 | `58993dcd` | 96 | 36.1 | 10,934 | 124 |
| 2026-12-21 10:24:04.204 | `1a357eab` | 233 | 193.2 | 14,691 | 0 |
| 2026-12-21 10:52:48.416 | `8609d241` | 702 | 184.6 | 311 | 0 |
| 2026-12-21 10:54:35.979 | `5e3f818f` | 718 | 48.3 | 804 | 0 |
| 2026-12-21 11:05:07.958 | `7585604a` | 831 | 59.7 | 19,864 | 175 |
| 2026-12-21 12:05:04.624 | `0ee0a87f` | 1832 | 35.0 | 1,753 | 0 |
| 2026-12-21 12:12:39.305 | `c8f1bf5d` | 1945 | 45.9 | 10,695 | 74 |
| 2026-12-21 17:36:35.304 | `02a38795` | 184 | 55.8 | 15,200 | 0 |
| 2026-12-22 06:49:13.931 | `c977df6d` | 273 | 42.8 | 6,865 | 0 |
| 2026-12-23 16:53:25.953 | `9dfd8e08` | 80 | 65.6 | 35,339 | 0 |
| 2026-12-23 17:00:48.032 | `07b76307` | 505 | 49.2 | 565 | 0 |
| 2026-12-23 17:01:01.354 | `17d93a22` | 225 | 96.3 | 23,540 | 94 |
| 2026-12-23 17:03:18.316 | `3dd17a69` | 232 | 96.6 | 13,928 | 101 |

### Representative partial stream record

Source: `-Code-O-omp-plugins/session_004.jsonl:505`.
This field projection preserves the recorded values. The thinking value shows only its final substring.

```json
{
  "id": "07b76307",
  "timestamp": "2026-12-23T17:00:48.032Z",
  "message": {
    "role": "assistant",
    "provider": "mistral-custom",
    "model": "deepseek-v4-1-flash-1017",
    "api": "openai-completions",
    "stopReason": "error",
    "errorMessage": "Upstream response stream was interrupted",
    "timestamp": 1798045198832,
    "responseId": "uuid_004",
    "content": [
      {
        "type": "thinking",
        "thinking": "But the plugin's zcode-app provider isn"
      }
    ],
    "usage": {
      "input": 0,
      "output": 0,
      "cacheRead": 0,
      "cacheWrite": 0,
      "totalTokens": 0,
      "cost": {"input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0, "total": 0}
    }
  }
}
```

Line 504 is a successful `bash` result for `toolCallId: "e7GKAF2U5"`.
Line 506 is a new assistant turn with `stopReason: "toolUse"` and a structured `bash` call.
The interruption occurs inside reasoning after completed tool results, not inside a persisted tool argument.

The matching application warning is exact:

```json
{"timestamp":"2026-12-24T01:00:48.040+08:00","level":"warn","pid":91627,"message":"agent turn ended with provider error","sessionId":"uuid_003","provider":"mistral-custom","model":"deepseek-v4-1-flash-1017","errorMessage":"Upstream response stream was interrupted","errorId":135168}
```

Source: `[OMP_LOGS]/omp.2026-12-24.91627.log:794`.
The log has no stack, HTTP status, response headers, or upstream request ID for this event.
`errorId: 135168` repeats across all 23 custom-provider warnings, including the HTTP 502 warning.
It cannot identify one request. Session timestamps and response IDs provide better correlation inputs.

### Application warnings without retained sessions

The recent application logs contain 22 upstream interruptions and one HTTP 502 provider error.
Sixteen warnings match retained session failure timestamps within one second.
The other seven warnings belong to four session IDs absent from every file path in the enumerated session tree.

| Application log and lines | Session ID | Local times, UTC+08:00 |
| --- | --- | --- |
| `omp.2026-12-21.2739.log:520,699,737,838` | `uuid_007` | 16:02:24.386, 16:09:55.340, 16:11:27.218, 16:17:19.062 |
| `omp.2026-12-21.28855.log:906` | `uuid_008` | 16:49:52.955 |
| `omp.2026-12-21.30762.log:33` | `uuid_009` | 23:16:54.632 |
| `omp.2026-12-22.72675.log:152` | `uuid_010` | 00:49:39.018 |

The retained primary sessions and current application logs therefore establish at least 29 distinct upstream interruptions.
This total is `22 session events + 22 log events - 15 matched interruption events`.
It does not add retries, aborts, or copied older lines.

Local tool artifacts also preserve two older application warnings from December 13.
Both refer to session `uuid_011`, which has no retained JSONL file.
The original `omp.2026-12-13.58903.log` is absent from the current application-log inventory.
The copied warning times are 04:49:42.366 and 05:20:54.802, UTC+08:00.
Source: `-Code-O-omp-plugins/session_005/local/41.log:35,40`.
Repeated copies of these two warnings were not counted as new failures.

### Historical duplicate thinking replay

All seven custom-provider HTTP request records contain:

```json
{
  "provider": "mistral-custom",
  "api": "openai-completions",
  "model": "deepseek-v4-1-flash-1017",
  "method": "POST",
  "url": "https://[PRIVATE_HOST]/v1/chat/completions",
  "errorResponse": {
    "status": 400,
    "message": "400 Expected at most one leading ThinkChunk, got 2 (type=invalid_request_error)"
  }
}
```

Each body has `stream: true`, `reasoning_effort: "max"`, `max_tokens: 64000`, and 13 tool definitions.
Each has an assistant message with both an array `content` thinking part and a string `reasoning_content`.
Headers include `Authorization` and `x-session-id`. Their values are omitted.

The seven exact request files are:

```text
1796519785124-268pulchh8d2l.json
1796519809769-3e4j1plmdpwda.json
1796519833088-32up5lehjehts.json
1796519877874-n39zw70j1eb.json
1796605874885-3o7s71p8pyah4.json
1796605920776-14spxyomkcncz.json
1796605956947-1pui1r00qkl2y.json
```

All paths start at `[OMP_LOGS]/http-400-requests/`.
The first offending assistant message has a structured `read` call with ID `chatcmplt`.
Its thinking text appears in two request fields.
This supports a replay-shape compatibility defect for those older requests.
No matching recent HTTP 400 record establishes that this defect still occurs with the current runtime.

### HTTP 502 retries

The 48 ordinary HTTP 502 entries and four retry-budget entries occur on December 14.
The first ordinary error is `2026-12-14T08:57:12.679Z`.
The last ordinary error is `2026-12-14T14:33:19.653Z`.
All 52 records have empty content and zero usage.

In the first sequence, session `uuid_012` records errors at lines 1691–1701.
Line 1691 records the first failure at 08:57:12.679Z.
Line 1692 records another failure at 08:57:34.930Z.
Line 1701 records `Retry budget exhausted after 10 retries` at 09:01:37.718Z.
These entries establish a bounded retry sequence, not an infinite tool loop.

The separate December 21 error uses `Upstream service temporarily unavailable`.
Its application warning explicitly records `errorStatus: 502`.
Source: `omp.2026-12-21.50056.log:504` and session entry `230cb782`, line 234.

## Tool-use audit

| Check | Result |
| --- | ---: |
| Structured tool-call blocks | 17,028 |
| Tool-call turns | 14,024 |
| Turns with multiple calls | 1,719 |
| Calls within those multi-call turns | 4,723 |
| Maximum calls in one turn | 8 |
| Missing or empty call IDs | 0 |
| Duplicate call IDs within a session | 0 |
| Missing results for custom-provider calls | 0 |
| Duplicate results for those calls | 0 |
| Result tool-name mismatches | 0 |
| Non-object argument values | 0 |
| Empty argument objects | 0 |
| Invalid JSON in present `partialArgs` | 0 |
| `toolUse` without a call, or calls under another stop reason | 0 |
| Multi-call result order inversions in the stored records | 0 |
| Linked results with `isError: true` | 626 |

All 191 successful `stop` turns contain nonempty text.
The 77 empty-content turns comprise 62 errors and 15 aborts. None is a successful empty reply after a tool result.

The audit also compared consecutive calls by tool name and arguments, excluding only the display-intent field `i`.
It found four runs of at least three identical calls. Every run contains exactly three calls and successful results.
Two runs read the same file repeatedly. Two runs use `wait`.
Sources: S028 lines 451–457, S011 lines 3116–3125 and 3695–3703, and S092 lines 37–43 in the inventory.
No unbounded repeated tool sequence is visible in this retained record.

Mixed-provider sessions contain another 2,171 tool results for other providers.
Those are not missing custom-provider calls and are excluded from the match table.
The scan checks the persisted representation. It cannot reveal a call that the server never forwarded.

| Tool | Calls |
| --- | ---: |
| `bash` | 11,383 |
| `read` | 3,180 |
| `grep` | 1,040 |
| `write` | 813 |
| `edit` | 354 |
| `glob` | 130 |
| `wait` | 63 |
| `todo` | 46 |
| `eval` | 7 |
| `find` | 6 |
| `web_search` | 5 |
| `ask` | 1 |

### Observable tool execution problems

The 626 error results do not imply malformed API tool calls.
The largest recurring groups concern the local execution policy and command content.

| Exact result prefix or class | Count | Interpretation |
| --- | ---: | --- |
| `Direct deletion is not allowed in this environment for files without Git records.` | 85 | Local file-operation policy rejected the command. |
| `Cannot determine the write target. Use a literal path or a move that cannot overwrite files.` | 75 | Local policy could not resolve a write target. |
| `The operation would replace content without a verified clean Git record.` | 36 | Local file-operation policy rejected replacement. |
| `timeout must be more than 0 and at most 600 s, not 900` | 5 | Nested `hc` command rejected a timeout value. |
| Other command or tool errors | 425 | Includes missing paths, shell quoting, edit mismatches, and build failures. |
| Total | 626 | |

The first three groups total 196 actual local policy rejections.
Other examples include seven shell results with `unexpected EOF while looking for matching` quotes.
There are 31 failed `edit` results and 323 successful `edit` results.

No linked error result starts with a standard missing-required-parameter or schema-validation error in the inspected text.
Full historical tool schemas are available only in the seven saved December 6–7 requests.
Those old schemas require `edit.path`, `edit.old_string`, and `edit.new_string`.
Later recorded `edit` calls use `input` and have 323 successful results.
Applying the old schema to later calls would falsely classify all 354 later edits as invalid.

### Markup and tool confusion

The markup scan found two candidate blocks in the custom-provider assistant content.
Both are thinking text, not emitted XML calls or plain-text JSON tool arrays.

| Session entry | Stored evidence | Result |
| --- | --- | --- |
| `uuid_013`, line 69 | Thinking discusses `tool_calls` and connector names. | Turn also emits a structured tool call. |
| `uuid_001`, line 232 | Thinking says the history uses a `<tool_calls>` block. | Turn ends with an upstream error and no structured call. |

Some interrupted thoughts discuss `tool_denied`, connector discovery, and alternative tool paths.
These statements alone do not establish actual local tool failures.
For example, entry `c977df6d` follows a successful `bash` result at line 271.
The failed turn then describes a `tool_denied` error inside thinking without a new persisted tool invocation.
The next turn emits a normal structured `todo` call.

This pattern supports tool-interface confusion or hidden upstream tool activity as a hypothesis.
The retained client record cannot distinguish those causes.
The 196 actual policy rejections remain a separate, directly observed class.

## Provider comparison

| Provider | Retained turns | `error` | `aborted` | Tool-call turns | Last assistant entry, UTC |
| --- | ---: | ---: | ---: | ---: | --- |
| `mistral-custom` | 14,332 | 85 | 32 | 14,024 | 2026-12-23 18:06:26.216 |
| Built-in `mistral` | 8,029 | 3 | 15 | 7,873 | 2026-12-17 18:27:24.112 |
| `zcode-app` | 10,056 | 147 | 36 | 9,733 | 2026-12-23 18:19:24.063 |

The built-in Mistral history starts on November 29. The custom history starts on December 5.
The time windows, tasks, runtime versions, and endpoints differ. These totals are descriptive, not a controlled reliability comparison.

The built-in Mistral errors comprise one rotated-key HTTP 401, one HTTP 402 budget error, and one interrupted-stream error.
Its aborts comprise 14 explicit user interrupts and one `Request was aborted`.
The ZCode records have distinct startup, active-stream timeout, socket, and provider-business errors.
For example, 65 entries report `Timed out waiting for active ZCode streams to finish.`
None of those strings should be merged with the custom provider's upstream-interruption class.

## Supported correlations and open hypotheses

| Observation | Supported conclusion | Remaining dependency |
| --- | --- | --- |
| Every custom upstream interruption uses `error`, while explicit user stops use `aborted`. | The client records distinguish these classes. | Server logs must identify the upstream termination cause. |
| All interrupted turns have partial thinking, no structured call, and zero usage. | The request failed before the client received a usable tool-call termination and usage record. | Inspect the server stream terminal event and error mapping. |
| Calls and results match throughout 17,028 persisted calls. | A repeated persisted ID or argument-JSON defect is not visible. | Server-side dropped calls need server evidence. |
| Seven HTTP 400 bodies replay thinking in two fields. | Historical request-shape incompatibility is directly observable. | Map the historical client adapter and server normalization path. |
| Request durations span 9.8–193.2 seconds. | One fixed wall-clock timeout does not explain all cases. | Compare server timeout, cancellation, and internal tool events. |
| Prior successful prompt sizes include 56,414 through 244,062 tokens. | Interruptions occur after different recent context sizes. | Failed requests have no exact prompt usage snapshot. |
| Some thinking describes tools that never appear as client calls. | Tool-interface confusion or hidden upstream tool activity merits investigation. | Correlate the saved response IDs with upstream runtime traces. |

The previous successful prompt sizes are neighboring measurements, not exact sizes of failed requests.
No retained failure has a `contextSnapshot` field.
The evidence does not establish a context-size threshold, a specific SSE parser failure, or a parallel-call limit.

## Caveats and not found

- The files were live. Counts describe the captured inventory and read times, not an atomic filesystem snapshot.
- Four recent session IDs occur only in application warnings. Their partial content and usage cannot be recovered from retained JSONL files.
- All 215 custom-session pointers refer to absent paths. They add no recoverable sessions.
- Current logs contain no December 23 application-log file. UTC session dates and local log dates use different time zones.
- The audit found no raw SSE capture, packet trace, or per-interruption response headers.
- The exact client-to-server request body exists only for seven older custom-provider HTTP 400 events.
- No server log or container runtime trace establishes the internal reason for `Upstream response stream was interrupted`.
- The tool-result classification uses stored result text and error flags. Long tool-result previews were limited to 1,800 characters per block during analysis.
- The full JSONL lines were read and parsed before that preview limit. Call IDs, arguments, partial arguments, usage, and stop fields remained complete.
- No credential store, auth token file, `.env` content, cookie database, or keychain value was read.

The coordinator owns source-code attribution and any fix plan. This report supplies local evidence for that stage.
