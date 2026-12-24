# Stage 3: Patched production live verification

Date: 2026-12-24. Host: macOS arm64. Live requests ran from 10:25 to 10:29 UTC.

## Result

All requested behavior checks passed with the observation limit stated below.
The four natural cases returned five valid caller calls in four physical requests.
The controlled cases returned six valid caller calls across five gateway turns.
Production recorded one bridge activation and four corrective hints.

The run used 14 physical requests: 12 ACP requests and two direct HTTP requests.
The first direct request omitted the production Vibe HTTP payload and User-Agent.
It returned HTTP 402.
The corrected driver used the existing production payload builder and passed the direct HTTP settlement check.
The report retains both direct requests in the request count.

The gateway consumes the internal `resumed` event.
The driver confirmed the production resume branch through session, pending-prompt, worker, and RPC identity.
It did not capture a separate emitter callback.

## Actual code and runtime

| Item | Verified value |
| --- | --- |
| Upstream source | Sub2API `v0.2.32` |
| Base commit | `998890b2d8841464191cea06a297b27d39adb2f6` |
| Production patches | All six current Mistral patches, applied with `git apply --binary` |
| Application check | Application succeeded without a rejected hunk |
| Production source check | Reverse application check passed for all six current patches |
| Temporary checkout | `/tmp/sub2api-stage3-patched-live` |
| Go | `go1.27.5 darwin/arm64` |
| Runtime | Official local binary, `vibe-acp 3.2.0` |
| Runtime installation | Production installer downloaded the official release into the temporary checkout |
| Credential | One active API-key record selected with `provider = 'mistral'` |
| Target | `https://api.mistral.ai/v1/chat/completions` |
| Model | `deepseek-v4-1-flash-1017` |
| ACP request settings | `stream: true`, `max_tokens: 32768`, `reasoning_effort: "max"` |
| Direct request limit | `max_tokens: 64` |
| GOCACHE | `[HOST_GOCACHE]` |
| GOMODCACHE | `[HOST_GOMODCACHE]` |

The build and runtime used one isolated checkout.
The build used the existing host Go caches directly.
No cache copy entered the checkout.
The temporary package driver compiled against the applied production source.
It called `OpenAIGatewayService.forwardViaMistralACP` for every ACP gateway turn.

The input file was `compliant-5item-paired-inputs.json` in this research directory.
It supplied the retained OMP 19.7.0 system message and all 12 caller tool schemas.
The system message contained 17,431 UTF-8 bytes.
The `bash.i` property existed and remained optional.
R1 and R2 contained one retained message each.
R3 and R4 contained 36 and 30 retained messages, respectively.

## Observation method

A transparent loopback observer captured the original Vibe request and production response bytes in memory.
The `HTTPUpstream` observer captured the physical request and official response bytes in memory.
It enforced `bytes.Equal` on the raw `messages[0]` JSON slice before and after production egress.
It repeated that check after each controlled stimulus.
It rejected every target except the exact official HTTPS endpoint.
It disabled redirects and proxy use for physical model requests.

Only S1, S2, S3a, and S3b changed their first physical request as controlled stimuli.
S1 and S2 advertised direct `bash` and `read`, with `tool_choice: "any"` and physical `parallel_tool_calls: true`.
The original S2 caller request retained `parallel_tool_calls: false`.
S3a and S3b constrained the first `run_typescript` code property with an enum and a forced function choice.
Every later request used the unchanged production egress path.

The driver supplied no history formatter, bridge, corrective-hint implementation, or emitter override.
Production `serveChat`, `acpEgressBridge`, and `applyEgressCorrectiveHints` handled all response conversion and recovery.
The real Vibe runtime executed TypeScript and called the production MCP server.
The driver checked caller calls at the gateway boundary without executing caller shell commands.
The schema checker used the existing `jsonschema-go` library and each complete declared caller schema.

## Scenario results

Time measures gateway invocation through caller stream closure.
Every ACP turn returned HTTP 200, one caller `[DONE]`, and zero invalid caller SSE frames.
Every caller call passed its declared JSON Schema.
All nine ACP gateway turns completed without `UP` or six-attempt-limit failures.

| Scenario | Result | Caller calls | Physical requests | Time, s | Bridge | Hints | Keepalive comments |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| R1 | PASS | `read` | 1 | 3.655286 | 0 | 0 | 0 |
| R2 | PASS | `read` | 1 | 3.205684 | 0 | 0 | 0 |
| R3 | PASS | `bash`, `bash` | 1 | 13.341999 | 0 | 0 | 9 |
| R4 | PASS | `bash` | 1 | 6.829063 | 0 | 0 | 4 |
| S1 initial | PASS | `bash`, `read` | 1 | 3.801493 | 1 | 0 | 1 |
| S1 warm | PASS | `bash` | 1 | 5.672764 | 0 | 0 | 0 |
| S2 | PASS | `bash` | 2 | 6.868481 | 0 | 2 | 3 |
| S3a | PASS | `bash` | 2 | 6.419574 | 0 | 1 | 3 |
| S3b | PASS | `bash` | 2 | 16.873093 | 0 | 1 | 12 |

### Natural cases preserve the caller contract

All four natural cases kept `messages[0]` byte-identical.
Their physical tool arrays contained only `run_typescript`.
They contained no `search_tool_functions` or native `bash` schema.
The four turns produced zero native denial results, zero emitted `tools.client.*` code paths, and zero interruptions or attempt-limit failures.
Their production bridge and hint counters both remained zero.

| Case | Historical tool records | Original `<tool_calls>` tags | Double `mcp_` prefixes | History result |
| --- | ---: | ---: | ---: | --- |
| R1 | 0 | 0 | 0 | Not applicable. No historical tool calls. |
| R2 | 0 | 0 | 0 | Not applicable. No historical tool calls. |
| R3 | 19 | 0 | 0 | PASS |
| R4 | 13 | 0 | 0 | PASS |

R3 and R4 used `<historical_tool_call name="tools.mcp_sub2api_...">` records.
Every observed historical route contained one `mcp_` prefix.

### S1 bridges two real calls and resumes the same prompt

The official model emitted direct `bash` and `read` calls on physical request 1.
Production converted them into one `run_typescript` call with `Promise.all` and the current MCP routes.
The real Vibe runtime returned both calls to the caller boundary.
Production recorded `bridge_activations = 1` and `corrective_hints = 0`.

The first thinking frame arrived at 2,059.081 ms after the physical request started.
The production loopback writer started its relay after 0.569 ms.
The physical `[DONE]` marker arrived at 2,925.699 ms.
The relay started 866.049 ms before physical completion.
The observer found identical source and relayed text and reasoning.

| Preserved response field | Source and production bridge value |
| --- | --- |
| `id` | `hexid_007` |
| `model` | `deepseek-v4-1-flash-1017` |
| `created` | `1798107961` |

The continuation added the matching assistant calls and synthetic successful tool results only.
The driver submitted those results after 0.000213958 seconds.
The same gateway service returned `bash` with `command: "printf warm-ready"`.
The worker, session object, and pending `prompt.done` channel remained identical.
The worker RPC sequence remained at 5 across both physical requests.
These observations establish warm continuation with zero cold session or prompt RPCs.
The production resume branch emits `resumed`, which the gateway consumes internally.

### S2 preserves both original frames before production recovery

The original caller request set `parallel_tool_calls: false`.
The first controlled model response still contained two direct calls.
Production forwarded both original calls with `bridge_activations = 0`.
All seven source tool frames appeared verbatim in the Vibe response.
The complete source and relayed responses each contained 8,873 bytes.
The observer found no dropped call, duplicated text, or changed reasoning.

The real runtime returned two `InvalidToolCall` failures.
Production added two correlated routing notes on Round 2.
The model recovered through `run_typescript` and the current MCP `bash` route.
The caller received one valid `bash` call with `command: "printf recovered"`.

### S3a and S3b recover from real runtime envelopes

| Scenario | Controlled Round 1 path | Real failure class | Round 2 routing notes | Caller recovery |
| --- | --- | --- | ---: | --- |
| S3a | `tools.file_system.bash` | `ToolError`, `tool_denied` | 1 | Valid MCP `bash` call |
| S3b | `tools.client.bash` | `TypeError` | 1 | Valid MCP `bash` call |

Both rounds of both scenarios kept `messages[0]` byte-identical.
Production turn results and logs each recorded one corrective hint per scenario.
Both recovered calls used `command: "printf controlled"`.
Round 2 emitted the current `tools.mcp_sub2api_*.bash` route.
S3b contained one intentionally injected client-path call on Round 1 and none on Round 2.

## Physical wire and usage ledger

Physical time ends when the observer reads the official `[DONE]` marker.
Response bytes count the raw official stream before production processing.
Relay bytes count the production loopback response to Vibe.
Input and output columns contain the official response usage values.
Cached input is a subset of input tokens.

| Request | Request bytes | Response bytes | Relay bytes | Physical time, ms | Input tokens | Output tokens | Cached input |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| R1.1 | 54,777 | 5,550 | 5,550 | 2,488.262 | 14,224 | 94 | 0 |
| R2.1 | 54,544 | 5,159 | 5,159 | 2,540.124 | 14,149 | 87 | 4,864 |
| R3.1 | 140,922 | 198,427 | 198,427 | 12,659.408 | 39,470 | 2,170 | 0 |
| R4.1 | 68,900 | 44,003 | 44,003 | 6,278.265 | 18,753 | 561 | 0 |
| S1.1 | 55,348 | 18,641 | 16,590 | 2,925.699 | 14,590 | 252 | 1,536 |
| S1 warm | 56,357 | 3,960 | 3,960 | 5,522.913 | 14,504 | 71 | 12,800 |
| S2.1 | 55,066 | 8,873 | 8,873 | 3,993.001 | 14,593 | 161 | 0 |
| S2.2 | 56,650 | 9,739 | 9,739 | 2,043.457 | 14,650 | 155 | 12,800 |
| S3a.1 | 49,993 | 36,149 | 36,149 | 3,995.704 | 12,970 | 421 | 0 |
| S3a.2 | 57,764 | 8,690 | 8,690 | 1,709.960 | 14,819 | 108 | 12,800 |
| S3b.1 | 49,983 | 13,562 | 13,562 | 3,603.452 | 12,980 | 185 | 1,536 |
| S3b.2 | 56,427 | 9,224 | 9,224 | 12,485.671 | 14,520 | 125 | 12,800 |
| HTTP initial, 402 | 133 | 489 | Not applicable | 1,361.359 | Not reported | Not reported | Not reported |
| HTTP corrected, 200 | 395 | 1,274 | Not applicable | 1,465.097 | 10 | 3 | 0 |

Every ACP physical request used the required model, token limit, and reasoning effort.
Every production tool array contained only `run_typescript` before the controlled first-round stimuli.
All 12 ACP physical requests passed the strict first-message byte comparison.
All 12 source and production response pairs preserved `id`, `model`, and `created`.
Their text and reasoning also matched exactly.
All 12 source and relay streams ended with one `[DONE]` and zero invalid frames.

The nine ACP turn results reported 12 physical attempts in total.
Their billing totals equaled the sums of their physical attempt usage.
ACP totals were 200,222 input tokens, 4,390 output tokens, and 59,136 cached input tokens.
Each caller usage chunk matched the last measured physical attempt.
The corrected direct request added 10 input tokens and three output tokens.

## Production log correlation

All nine gateway turns produced `Mistral ACP turn completed` at debug level.
Each log contained `account_id`, `model`, `response_id`, `request_id`, `attempts`, `bridge_activations`, and `corrective_hints`.
Each `response_id` matched the caller SSE envelope and the active production turn in the observer.
The upstream supplied no `X-Request-Id` header on these requests.
Production therefore generated the log `request_id` values.

| Turn | Correlated `response_id` | Attempts | Bridge | Hints |
| --- | --- | ---: | ---: | ---: |
| R1 | `uuid_047` | 1 | 0 | 0 |
| R2 | `uuid_048` | 1 | 0 | 0 |
| R3 | `uuid_049` | 1 | 0 | 0 |
| R4 | `uuid_050` | 1 | 0 | 0 |
| S1 initial | `uuid_051` | 1 | 1 | 0 |
| S1 warm | `uuid_052` | 1 | 0 | 0 |
| S2 | `uuid_053` | 2 | 0 | 2 |
| S3a | `uuid_054` | 2 | 0 | 1 |
| S3b | `uuid_055` | 2 | 0 | 1 |

## Keepalive and direct HTTP settlement

R3 also supplied the live keepalive check without another model request.
The gateway used `StreamKeepaliveInterval = 1` and `StreamDataIntervalTimeout = 60`.
R3 ran for 13.341999 seconds and included 1,945 reasoning tokens.
Its caller stream contained nine exact `: keepalive\n\n` comments and 80 valid JSON data frames.
The parser found zero mixed-frame errors and one clean `[DONE]` marker.
The full ACP run contained 32 valid keepalive comments.

The first direct HTTP driver call omitted the production Vibe HTTP metadata and User-Agent.
The official API returned HTTP 402, with no SSE completion or usage.
This request did not establish settlement behavior.

The corrected driver called `buildMistralHTTPPayload` with `mistralModeVibeHTTP` and used `mistralLaneUserAgent`.
It then called the actual `sendMistralUpstream` and `mistralCCResponseNormalizer` functions.
The corrected request used the same built-in credential, official target, model, and 64-token limit.

| Direct HTTP acceptance check | Observed result |
| --- | --- |
| HTTP status | 200 |
| Complete normalized JSON chunks | 4 |
| Invalid normalized chunks | 0 |
| Finish reason | `stop` |
| Complete `data: [DONE]` | Present |
| Next normalizer read | `n = 0`, `io.EOF` |
| Time for that read | 0.000 ms at microsecond resolution |
| Additional source reads after `[DONE]` | 0 |
| Usage | Input 10, output 3, total 13 |
| Request duration | 1.465376 seconds |

The direct HTTP test did not call the ACP runtime.
The settlement check used the real network response.
Its immediate EOF result required no additional upstream read.

## Secret scan and cleanup

The controller selected only the built-in `mistral` credential and passed it through the child environment in memory.
It did not pass the credential in command arguments or write it to a file.
The controller sanitized process output before it returned any output.
The observer kept raw request and response bytes only in memory.

Final report scan:

```json
{"authorized_key_matches":0,"configured_private_host_matches":0,"token_pattern_matches":0,"read_errors":0}
```

The scan compared the final report with the authorized credential and configured endpoint hostnames in memory.
It also checked bearer-token and API-key text patterns.

The temporary checkout measured 527 MiB before cleanup.
The native `/usr/bin/trash --verbose` command returned exit code 0 and this confirmation:

```text
# Moved "/tmp/sub2api-stage3-patched-live" to "[HOST_TRASH]/sub2api-stage3-patched-live"
```

Both original paths were absent after the move:

```text
/tmp/sub2api-stage3-patched-live
/private/tmp/sub2api-stage3-patched-live
```

The repository status comparison found this report as the only path added by this worker.
The initial status already included modified submodule and spec entries, untracked task artifacts, and `.vscode/settings.json`.
Those pre-existing entries remained in the final status.
The worker changed no tracked repository file.
The final `git diff --check` returned exit code 0.

## Scope and limits

This run checks actual production behavior for the selected live cases.
It does not replace the existing automated regression suite or a full release build.
The natural cases contain no controlled first-round tool injection.
The fallback cases use controlled first-round stimuli to reach the real production recovery paths.
The warm resume event has branch evidence rather than a separate gateway callback record.
