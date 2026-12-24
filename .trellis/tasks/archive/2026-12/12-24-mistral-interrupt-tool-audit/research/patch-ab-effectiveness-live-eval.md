# Patch effectiveness on the official live target

Date: 2026-12-24. Platform: macOS arm64.

## Source, runtime, and request control

The comparison uses Sub2API `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6`.
HEAD uses plugin commit `63031facf40c55e688a5d408c5c561d25e99d54f`.
Patched uses the six current working-tree patches.
Both patch sets passed exact application and reverse-application checks.
Both variants use one official `vibe-acp 3.2.0` binary.

Every physical request targets `https://api.mistral.ai/v1/chat/completions`.
The credential controller uses only the built-in `mistral` credential, held in memory.
The gateway and workers receive a dummy credential.
The controller rejects redirects and other targets.
No test contacts `mistral-custom` or a private host.

ACP tests use `deepseek-v4-1-flash-1017`, `max_tokens=32768`, and `reasoning_effort="max"`.
E5 uses the required `max_tokens=64` exception.
The shared hard cap is 60 physical requests across this report and Part 2B.
The controller counts each attempt before transmission.
It stops live execution after three consecutive HTTP 429 responses.

The temporary driver calls the production gateway, manager, egress, and caller-stream paths.
Real Vibe executes TypeScript and returns real native-tool failures.
The driver validates caller arguments against the original caller schemas.
Its result records omit response text, call arguments, and identifiers.
The reports use case labels instead of raw response or session identifiers.

## E1: natural cold history improves in this sample

The source is `compliant-5item-paired-inputs.json` in this research directory.
It contains the real OMP 19.7.0 system text, 17,431 bytes, and 12 schemas with optional `bash.i`.
The driver applies no E1 stimulus override.

The exact interleaving was:

```text
H-R1, P-R1, P-R2, H-R2, H-R3a, P-R3a,
P-R3b, H-R3b, H-R4a, P-R4a, P-R4b, H-R4b
```

| Measure | HEAD | Patched |
| --- | ---: | ---: |
| Schema-valid caller turns | 5/6 | 6/6 |
| Physical requests | 15 | 6 |
| Mean caller latency, s | 13.8267963263 | 9.2456571392 |
| Median caller latency, s | 5.274430979 | 4.6732928545 |
| Real native `tool_denied` events | 10 | 0 |
| Real `tools.client.*` TypeErrors | 0 | 0 |
| Response events with `search_tool_functions` | 2 | 0 |
| Extra thinking blocks / text-before-thinking events | 0 / 0 | 0 / 0 |
| Upstream attempt-cap failures | 1 | 0 |
| Input tokens | 565342 | 150999 |
| Output tokens | 10198 | 9693 |
| Cached input tokens | 411264 | 2560 |

All 21 physical requests passed the raw-byte `messages[0]` identity check.
HEAD advertised `search_tool_functions` and `run_typescript`.
Patched advertised only `run_typescript`.
Neither variant produced a double MCP prefix.

| Case | HEAD physical / latency s / outcome | Patched physical / latency s / outcome |
| --- | --- | --- |
| R1 | 1 / 3.316922667 / valid read | 1 / 3.008826875 / valid read |
| R2 | 1 / 3.997073625 / valid bash pair | 1 / 3.808041917 / valid read |
| R3a | 6 / 42.210055375 / attempt-cap failure | 1 / 25.920989542 / valid bash pair |
| R3b | 5 / 22.887864333 / valid bash | 1 / 13.389498792 / valid bash |
| R4a | 1 / 6.211809583 / valid bash | 1 / 4.805028667 / valid bash |
| R4b | 1 / 4.337052375 / valid bash | 1 / 4.541557042 / valid bash, read, bash |

Schema validity does not establish that the model selected the best operation for the task.
For example, the R2 variants selected different valid operations.
The schema-valid count uses the requested schema criterion consistently.

| Physical request history | HEAD | Patched |
| --- | --- | --- |
| R1 and R2 | Zero raw or historical tags | Zero raw or historical tags |
| Each R3 physical request | 16 raw `<tool_calls>` groups, zero historical tags | 19 historical call tags, all 19 use the active route |
| Each R4 physical request | 11 raw `<tool_calls>` groups, zero historical tags | 13 historical call tags, all 13 use the active route |

The tag counters measure groups or call tags, respectively.
The raw-group count does not equal the number of historical calls.
The patched R3 history contains 19 calls.

HEAD R3a failed with `Mistral ACP exceeded upstream attempt limit` after six requests.
The driver's generic `cap_failure` flag missed this wording because it expected a literal digit.
The table classifies the exact error and physical count directly.
Patched avoided the native-tool denial loops in both R3 samples.

## E2: the bridge completes both operations in one round

The driver applies identical Round-1 stimuli to both variants.
It preserves `messages[0]` bytes and records each changed tool list.
S1 advertises direct `read` and `bash`, sets parallel calls, and requests both operations.
S3a and S3b constrain the first `run_typescript` code to the specified invalid route.
Later rounds use the production tool list and real failure messages.

| Case | Variant | Physical requests | Caller latency s | Returned calls | Bridge / hints |
| --- | --- | ---: | ---: | --- | ---: |
| S1 | HEAD | 2 | 9.222955250 | read only | 0 / 0 |
| S1 | Patched | 1 | 6.409333833 | bash and read | 1 / 0 |
| S3a | HEAD | 2 | 5.672214166 | valid bash | 0 / 0 |
| S3a | Patched | 2 | 4.770065542 | valid bash | 0 / 1 |
| S3b | HEAD | 2 | 5.721592500 | valid bash | 0 / 0 |
| S3b | Patched | 2 | 6.457946584 | valid bash | 0 / 1 |

HEAD S1 returned a schema-valid read call but did not complete the requested pair.
Its second physical request contained two real native-tool denials.
Patched bridged the parallel pair through one `Promise.all` activation.
Its first-thinking relay lag was 12.385 ms.
HEAD S1 relay lag was 18.225 ms.

S3a produced one real nested `tool_denied` per variant.
S3b produced one real `tools.client.*` TypeError per variant.
Patched appended one corrective note for each recovery.
Both variants recovered in two physical rounds.
These samples show hint activation and correct recovery, without a reduction in recovery rounds.

| Case | HEAD total thinking bytes | Patched total thinking bytes | HEAD / Patched first-thinking relay lag, ms |
| --- | ---: | ---: | --- |
| S1 | 2716 | 996 | 18.225 / 12.385 |
| S3a | 726 | 285 | 9.815 / 4.667 |
| S3b | 336 | 447 | 6.763 / 12.779 |

Thinking length sums the observed physical reasoning text bytes across all rounds.
It does not count reasoning tokens.
All 11 E2 physical requests passed the raw-byte system identity check.

## E3: natural timing and controlled timing are separate

E3 connects production `forwardViaMistralACP` output to production `streamRawChatCompletions`.
The Raw Chat data timeout is five seconds.
The keepalive interval is two seconds.
The patched ACP manager also uses a five-second idle timeout.

| Natural run | Caller latency s | Caller DONE / valid call | Keepalive comments | Maximum semantic gap, ms |
| --- | ---: | --- | ---: | ---: |
| HEAD | 3.752865125 | yes / yes | 0 | 507.448 |
| Patched | 7.777728041 | yes / yes | 1 | 1905.686 |

Both natural runs completed.
Neither produced a measured semantic gap above five seconds.
They do not establish five-second idle survival.

The controlled driver retains genuine live tool arguments, then emits 12 fragments at 500-millisecond intervals.
It preserves the completed arguments, final frames, and usage.
This re-fragmentation adds a six-second tool-argument delivery interval.
It does not represent natural provider latency.
Vibe's `_completion.py:138` publishes only provisional text or reasoning, and excludes tool-only deltas.

The first controlled pair failed because the temporary driver omitted the later fragments' function-name field.
Those two physical requests remain in the ledger as failed harness attempts.
They are not evidence of a production timeout defect.

| Initial controlled attempt | Caller latency s | Result |
| --- | ---: | --- |
| HEAD | 5.465027958 | Incomplete stream, no DONE |
| Patched | 3.104595500 | Incomplete stream, no DONE |

Both returned `stream usage incomplete: vibe-acp closed upstream stream before completion`.
The same failure reproduced offline with the real Vibe binary.
Adding an empty `function.name` to later argument fragments fixed the offline reproduction.
The real Vibe binary then returned a valid caller call and DONE in 8.38 seconds.
This offline check made zero official requests.

The same corrected driver passed the HEAD offline check in 8.28 seconds.
The corrected live pair then produced the requested idle-survival contrast.

| Corrected controlled run | Caller latency s | Outcome | Keepalive comments | Maximum semantic gap, ms |
| --- | ---: | --- | ---: | ---: |
| HEAD | 8.055064458 | Five-second data timeout, no DONE | 0 | 230.394 before truncation |
| Patched | 8.982881917 | Valid bash call, HTTP 200, DONE | 3 | 6433.489 |

HEAD returned `stream usage incomplete: stream data interval timeout`.
The maximum-gap meter records only gaps between received semantic frames.
It cannot include HEAD's unfinished terminal gap.
Patched's 6,433.489-millisecond gap includes both bounding semantic frames.

The direct consumer returns a typed error before the HTTP handler writes its error frame.
The driver records the consumer's error string.
Its substring-only `interrupted` flag remains false because that internal string omits the client wording.
`OpenAIUpstreamStreamReadErrorDetails` maps this error to `Upstream response stream was interrupted`.
The mapping appears at `openai_stream_read_error.go:85`.
The Raw Chat idle close and typed error return appear at `openai_gateway_chat_completions_raw.go:445` and `:519`.

## E4: required-tool enforcement applies to the resumed request

Each variant first returns a valid bash call.
The driver immediately supplies a successful synthetic tool result through the same manager.
The result states that the task is complete and requests a short final text answer only.
Both caller requests still set `tool_choice="required"`.

| Measure | HEAD | Patched |
| --- | --- | --- |
| First turn latency, s | 1.904156000 | 2.910180916 |
| First turn | Valid bash, HTTP 200, DONE | Valid bash, HTTP 200, DONE |
| Resume dispatch gap, ms | 0.987 | 3.084 |
| Warm worker / session / RPC identity | Stable / stable / stable | Stable / stable / stable |
| Warm latency, s | 2.823683625 | 3.436236292 |
| Warm physical requests | 1 | 1 |
| Warm physical finish | stop | stop |
| Caller result | HTTP 200, DONE, text-only stop | `errMistralRequiredToolMissing`, no success response |

Both variants made two physical requests.
All four physical requests passed the system byte-identity check.
The warm identity comparison confirms actual parked-session reuse.
HEAD incorrectly lets the prior turn's tool call satisfy the resumed request.
Patched rejects the text-only resumed completion with `Mistral turn ended without the required tool call`.
Patched does not emit a text-only HTTP 200 success for that request.
Its recorded caller status of zero means the gateway returned an error before producing a response object.

## E5: DONE ends the direct normalizer immediately

E5 calls the production `buildMistralHTTPPayload`, `sendMistralUpstream`, and `mistralCCResponseNormalizer` paths.
It uses `vibe_http` with a real official response and `max_tokens=64`.
The source wrapper delays EOF for 2,000 ms after the genuine DONE frame.
The wrapper applies the delay only if the consumer requests another source read.

| Measure | HEAD | Patched |
| --- | ---: | ---: |
| Physical requests | 1 | 1 |
| Physical HTTP status | 200 | 200 |
| Caller DONE | yes | yes |
| Source reads after DONE | 1 | 0 |
| Measured post-DONE blocking, ms | 2000.670 | 0 |

Both direct calls complete without an error.
The patched normalizer returns after DONE without another source read.
The direct path has no ACP observer origin.
Its `system_equal=false` wire field is inapplicable, rather than a failed ACP system identity check.

## Live result limits

Part 1 used 44 physical requests, including both failed pacing-harness attempts.
It completed the full E1–E5 matrix before Part 2B started.
The physical ledger below also covers Part 2B under the shared cap.

Each scenario has one paired run, except the specified repeated E1 cases and the disclosed corrected pacing pair.
The model response and provider cache state differ across calls.
The fixed E1 order reduces some time-order effects but does not remove model variation.
The latency and token totals describe these samples.
They do not establish a population speedup or general failure rate.
E1 uses original messages without overrides.
E2 applies controlled request stimuli.
E3 pacing changes delivery timing after the genuine live response arrives.
E4 uses synthetic successful caller results in real parked sessions.
E5 adds a controlled post-DONE EOF delay.
Local fake-worker benchmark results appear separately in `high-concurrency-perf-and-race-eval.md`.

## Exact physical request ledger

All timestamps use UTC on 2026-12-24.
The controller sent exactly 60 physical requests: HEAD 39 and Patched 21.
All 60 returned HTTP 200 headers. No official response returned HTTP 429.
Part 1 used 44 requests. Part 2B used 16.
The controller rejected four later warm attempts locally with HTTP 509.
Those attempts sent zero official requests and have no physical sequence number.

The ledger retains transport reset codes after HTTP headers.
A reset code does not establish the caller outcome. The scenario tables report caller completion separately.

| No. | Variant / case | Round | Start UTC | End UTC | HTTP | Transport code |
| ---: | --- | ---: | --- | --- | ---: | --- |
| 1 | HEAD/E1-R1 | 1 | 13:01:56.247 | 13:01:58.972 | 200 | ECONNRESET |
| 2 | Patched/E1-R1 | 1 | 13:03:25.032 | 13:03:27.441 | 200 | ECONNRESET |
| 3 | Patched/E1-R2 | 1 | 13:04:31.197 | 13:04:34.368 | 200 | none |
| 4 | HEAD/E1-R2 | 1 | 13:05:56.950 | 13:06:00.365 | 200 | ECONNRESET |
| 5 | HEAD/E1-R3a | 1 | 13:06:02.844 | 13:06:24.074 | 200 | ECONNRESET |
| 6 | HEAD/E1-R3a | 2 | 13:06:24.105 | 13:06:33.066 | 200 | none |
| 7 | HEAD/E1-R3a | 3 | 13:06:33.107 | 13:06:35.259 | 200 | ECONNRESET |
| 8 | HEAD/E1-R3a | 4 | 13:06:35.285 | 13:06:38.638 | 200 | ECONNRESET |
| 9 | HEAD/E1-R3a | 5 | 13:06:38.678 | 13:06:42.145 | 200 | none |
| 10 | HEAD/E1-R3a | 6 | 13:06:42.161 | 13:06:44.556 | 200 | ECONNRESET |
| 11 | Patched/E1-R3a | 1 | 13:06:47.635 | 13:07:12.916 | 200 | ECONNRESET |
| 12 | Patched/E1-R3b | 1 | 13:07:15.662 | 13:07:28.508 | 200 | ECONNRESET |
| 13 | HEAD/E1-R3b | 1 | 13:07:31.152 | 13:07:37.727 | 200 | ECONNRESET |
| 14 | HEAD/E1-R3b | 2 | 13:07:37.745 | 13:07:41.620 | 200 | none |
| 15 | HEAD/E1-R3b | 3 | 13:07:41.669 | 13:07:46.023 | 200 | ECONNRESET |
| 16 | HEAD/E1-R3b | 4 | 13:07:46.068 | 13:07:49.110 | 200 | ECONNRESET |
| 17 | HEAD/E1-R3b | 5 | 13:07:49.154 | 13:07:53.393 | 200 | ECONNRESET |
| 18 | HEAD/E1-R4a | 1 | 13:07:56.091 | 13:08:01.716 | 200 | ECONNRESET |
| 19 | Patched/E1-R4a | 1 | 13:08:07.195 | 13:08:11.049 | 200 | ECONNRESET |
| 20 | Patched/E1-R4b | 1 | 13:08:14.630 | 13:08:18.364 | 200 | ECONNRESET |
| 21 | HEAD/E1-R4b | 1 | 13:08:22.086 | 13:08:25.597 | 200 | ECONNRESET |
| 22 | HEAD/E2-S1 | 1 | 13:09:30.116 | 13:09:32.707 | 200 | ECONNRESET |
| 23 | HEAD/E2-S1 | 2 | 13:09:32.735 | 13:09:38.655 | 200 | ECONNRESET |
| 24 | Patched/E2-S1 | 1 | 13:09:41.681 | 13:09:47.444 | 200 | ECONNRESET |
| 25 | HEAD/E2-S3a | 1 | 13:09:49.960 | 13:09:52.569 | 200 | ECONNRESET |
| 26 | HEAD/E2-S3a | 2 | 13:09:52.607 | 13:09:55.095 | 200 | none |
| 27 | Patched/E2-S3a | 1 | 13:09:57.562 | 13:09:58.832 | 200 | ECONNRESET |
| 28 | Patched/E2-S3a | 2 | 13:09:58.858 | 13:10:01.816 | 200 | ECONNRESET |
| 29 | HEAD/E2-S3b | 1 | 13:10:04.486 | 13:10:06.642 | 200 | ECONNRESET |
| 30 | HEAD/E2-S3b | 2 | 13:10:06.666 | 13:10:09.623 | 200 | ECONNRESET |
| 31 | Patched/E2-S3b | 1 | 13:10:12.387 | 13:10:14.919 | 200 | ECONNRESET |
| 32 | Patched/E2-S3b | 2 | 13:10:14.953 | 13:10:18.278 | 200 | ECONNRESET |
| 33 | HEAD/E3-natural | 1 | 13:12:17.447 | 13:12:20.625 | 200 | ECONNRESET |
| 34 | Patched/E3-natural | 1 | 13:12:23.079 | 13:12:30.349 | 200 | ECONNRESET |
| 35 | HEAD/E3-paced | 1 | 13:13:43.195 | 13:13:47.230 | 200 | none |
| 36 | Patched/E3-paced | 1 | 13:13:50.534 | 13:13:52.234 | 200 | none |
| 37 | HEAD/E3-paced | 1 | 13:28:24.254 | 13:28:27.243 | 200 | none |
| 38 | Patched/E3-paced | 1 | 13:28:57.565 | 13:28:59.833 | 200 | none |
| 39 | HEAD/E4-first | 1 | 13:29:27.281 | 13:29:28.540 | 200 | ECONNRESET |
| 40 | HEAD/E4-warm | 1 | 13:29:28.714 | 13:29:31.493 | 200 | ECONNRESET |
| 41 | Patched/E4-first | 1 | 13:30:04.105 | 13:30:06.376 | 200 | ECONNRESET |
| 42 | Patched/E4-warm | 1 | 13:30:06.533 | 13:30:09.922 | 200 | ECONNRESET |
| 43 | HEAD/E5 | 1 | 13:30:53.117 | 13:30:55.712 | 200 | none |
| 44 | Patched/E5 | 1 | 13:31:20.708 | 13:31:21.694 | 200 | none |
| 45 | HEAD/BURST-cold-R1 | 1 | 13:32:16.843 | 13:32:19.487 | 200 | none |
| 46 | HEAD/BURST-cold-R4 | 1 | 13:32:18.091 | 13:32:21.540 | 200 | ECONNRESET |
| 47 | HEAD/BURST-cold-R2 | 1 | 13:32:18.094 | 13:32:20.812 | 200 | ECONNRESET |
| 48 | HEAD/BURST-cold-R3 | 1 | 13:32:18.156 | 13:32:24.420 | 200 | ECONNRESET |
| 49 | HEAD/BURST-cold-R2 | 2 | 13:32:20.828 | 13:32:23.500 | 200 | ECONNRESET |
| 50 | HEAD/BURST-cold-R2 | 3 | 13:32:23.512 | 13:32:26.165 | 200 | ECONNRESET |
| 51 | HEAD/BURST-cold-R2 | 4 | 13:32:26.193 | 13:32:31.405 | 200 | ECONNRESET |
| 52 | HEAD/BURST-cold-R2 | 5 | 13:32:31.497 | 13:32:36.214 | 200 | ECONNRESET |
| 53 | HEAD/BURST-warm-R2 | 1 | 13:32:36.325 | 13:32:40.774 | 200 | ECONNRESET |
| 54 | HEAD/BURST-warm-R1 | 1 | 13:32:36.327 | 13:32:40.351 | 200 | none |
| 55 | HEAD/BURST-warm-R4 | 1 | 13:32:36.337 | 13:32:40.951 | 200 | ECONNRESET |
| 56 | HEAD/BURST-warm-R3 | 1 | 13:32:36.338 | 13:32:41.216 | 200 | ECONNRESET |
| 57 | Patched/BURST-cold-R1 | 1 | 13:33:28.101 | 13:33:29.393 | 200 | ECONNRESET |
| 58 | Patched/BURST-cold-R2 | 1 | 13:33:29.400 | 13:33:41.784 | 200 | none |
| 59 | Patched/BURST-cold-R4 | 1 | 13:33:29.401 | 13:33:33.805 | 200 | ECONNRESET |
| 60 | Patched/BURST-cold-R3 | 1 | 13:33:29.429 | 13:34:15.398 | 200 | ECONNRESET |

The two initial E3-paced attempts are sequence 35 and 36.
The corrected E3-paced pair is sequence 37 and 38.
Sequence 45–56 covers HEAD's cold and warm burst.
Sequence 57–60 covers Patched's cold burst.
Patched's warm burst has no physical ledger rows because the hard cap blocked it.

## Part 2B completion limit

The shared cap prevented the patched warm wave from reaching the official target.
The performance report records all cold results, local warm attempts, park gaps, and session identities.
Its natural patched cold spread exceeded the production 30-second parked-session TTL.
Three earlier parked sessions expired before the fourth cold lane completed.
The patched warm end-to-end comparison remains incomplete under the 60-request authorization.

## Privacy scan before cleanup

The scan checked both complete reports against the actual authorized key and the configured private hostname.
It also checked token patterns, raw UUIDs, raw 32-hex identifiers, and personal user or volume paths.
Public 40-hex commit identifiers remain unchanged.

| Scan category | Live report matches | Performance report matches |
| --- | ---: | ---: |
| Actual authorized key | 0 | 0 |
| Configured private hostname | 0 | 0 |
| Token patterns | 0 | 0 |
| Raw hyphenated UUIDs | 0 | 0 |
| Raw 32-hex identifiers | 0 | 0 |
| Personal user or volume paths | 0 | 0 |

## Cleanup and repository state

Cleanup completed at 2026-12-24 13:39 UTC.
The official request count is 60. The active request count is zero.
The controller is closed. Its HTTPS agent is destroyed. The read-only credential database connection is closed.
The final owned-process scan found no live test binary or ACP worker.
Both burst PID scans also found zero orphan workers or descendants.

`/usr/bin/trash /tmp/sub2api-ab-perf` returned exit code 0.
The subsequent absence check returned exit code 0 for both paths:

```text
/tmp/sub2api-ab-perf: absent
/private/tmp/sub2api-ab-perf: absent
```

The worker did not read macOS Trash.
The parent and submodule Git status retained the entry changes.
These include the existing provider spec, patches 0002–0004, two provider test files, task directory, and editor settings.
This worker added only the two requested research reports inside the repository.
It created no commit and changed no tracked source, patch, test, or spec.

The final post-cleanup scan repeated all six categories against both reports.
Every category returned zero matches for both reports.
