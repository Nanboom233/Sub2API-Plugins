# Candidate solution effectiveness on mistral-custom

Query: Measure cold-start risk and compare candidate tool-bridge instructions against the deployed model.
Date: 2026-12-24, Asia/Shanghai.
Provider: `mistral-custom`. Model: `deepseek-v4-1-flash-1017`.
Live evaluation status: Complete. The client sent 24 requests and received 30 schema-valid caller calls.
UTC window: `2026-12-23T20:01:41.832Z` to `2026-12-23T20:10:00.136Z`.

## 1. Historical timing supports a cold-start risk, with important exceptions

The analysis uses the exact 192 files in [the original inventory](omp-file-and-failure-inventory.md).
The files reproduce all 14,332 original custom turns, with no file-count or turn-count mismatch.
The cutoff remains `2026-12-23T18:06:26.216Z`.
The analysis does not include later live session entries.

A turn starts at `message.timestamp`.
The previous assistant ends at `message.completedAt`, when available, or its persisted entry timestamp.
`gap_s = (turn_start_ms - previous_assistant_end_ms) / 1000`.
The first custom turn has no gap.
Every nonfirst custom turn immediately follows a previous assistant from the same provider.
Thus the previous-assistant gap equals the previous-custom-assistant gap for this corpus.
No gap is negative or missing.

The coordinator supplied the 30-second parked-session TTL premise.
The first-turn and >30-second groups are cold-start indicators under that premise.
A ≤30-second gap alone does not establish a usable parked worker.
An earlier failed response, changed history, or another request can prevent reuse.

`Current overlap` means another session's custom request overlaps any part of the current request interval.
`Parked-gap overlap` means another session's custom request overlaps the interval between the previous assistant end and current start.
Both overlap columns are subsets of the ≤30-second group. They are not additional disjoint buckets.
These measurements count client request intervals. They do not establish actual server-side worker eviction.

### Distribution within each event group

| Group | N | First | Gap >30 s | Gap ≤30 s | ≤30 s, current overlap | ≤30 s, parked-gap overlap |
| --- | --- | --- | --- | --- | --- | --- |
| All turns | 14332 | 192 (1.340%) | 255 (1.779%) | 13885 (96.881%) | 6357 (44.355%) | 6096 (42.534%) |
| All UP | 22 | 2 (9.091%) | 5 (22.727%) | 15 (68.182%) | 5 (22.727%) | 4 (18.182%) |
| Tool-confusion UP | 14 | 2 (14.286%) | 5 (35.714%) | 7 (50.000%) | 2 (14.286%) | 1 (7.143%) |
| Other UP | 8 | 0 (0.000%) | 0 (0.000%) | 8 (100.000%) | 3 (37.500%) | 3 (37.500%) |
| Literal tool_denied | 25 | 0 (0.000%) | 6 (24.000%) | 19 (76.000%) | 8 (32.000%) | 6 (24.000%) |
| Multi-T | 113 | 0 (0.000%) | 33 (29.204%) | 80 (70.796%) | 31 (27.434%) | 30 (26.549%) |
| X→T | 135 | 18 (13.333%) | 36 (26.667%) | 81 (60.000%) | 31 (22.963%) | 30 (22.222%) |

### Event rates within each baseline timing bucket

| Event | First /192 | Gap >30 s /255 | Gap ≤30 s /13885 | Current overlap /6357 | Parked-gap overlap /6096 |
| --- | --- | --- | --- | --- | --- |
| All UP | 2 (1.042%) | 5 (1.961%) | 15 (0.108%) | 5 (0.079%) | 4 (0.066%) |
| Tool-confusion UP | 2 (1.042%) | 5 (1.961%) | 7 (0.050%) | 2 (0.031%) | 1 (0.016%) |
| Other UP | 0 (0.000%) | 0 (0.000%) | 8 (0.058%) | 3 (0.047%) | 3 (0.049%) |
| Literal tool_denied | 0 (0.000%) | 6 (2.353%) | 19 (0.137%) | 8 (0.126%) | 6 (0.098%) |
| Multi-T | 0 (0.000%) | 33 (12.941%) | 80 (0.576%) | 31 (0.488%) | 30 (0.492%) |
| X→T | 18 (9.375%) | 36 (14.118%) | 81 (0.583%) | 31 (0.488%) | 30 (0.492%) |

First turns and >30-second gaps total 447 turns, or 3.119% of the corpus.
They contain seven of 22 UP turns and seven of 14 tool-confusion UP turns.
All eight UP turns without tool confusion occur within 30 seconds of the previous assistant.

Seven tool-confusion UP turns also occur within 30 seconds.
Only one of those seven has another retained custom request in its parked gap.
Two have another retained custom request during the current request interval.
The cold-gap premise identifies concentrated risk, but a TTL change alone does not cover all observed tool-confusion failures.

The 14 tool-confusion UP entries include 13 policy-denial narratives and entry `3dd17a69`, which changes tool interfaces without a policy-denial literal.
The eight remaining UP entries have neither of those patterns.
The earlier [deep-dive report](omp-deep-dive-interrupts-and-tools.md) preserves their full block evidence.

### Every retained UP gap

| Source | Entry | Tool confusion | First | Gap s | Previous stop | Previous message | Parked-gap overlap | Current overlap |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S011:2909 | 3fc97e30 | yes | no | 60.052 | toolUse | toolResult/bash | no | no |
| S011:3674 | d6d85d95 | yes | no | 34.149 | toolUse | toolResult/bash | no | no |
| S031:12 | 167fbf1d | yes | yes | — | — | user | no | no |
| S031:109 | f9e14214 | yes | no | 36.905 | toolUse | toolResult/bash | no | no |
| S082:294 | 80eb5b26 | no | no | 0.061 | toolUse | toolResult/bash | yes | yes |
| S109:12 | 50cd4cd5 | yes | yes | — | — | user | no | no |
| S109:309 | 03b3387b | no | no | 0.029 | toolUse | toolResult/bash | no | no |
| S127:434 | f9434c01 | yes | no | 0.061 | toolUse | toolResult/read | no | no |
| S127:437 | 19a4966d | yes | no | 27.333 | error | user | no | no |
| S139:96 | 58993dcd | yes | no | 163.253 | toolUse | toolResult/wait | no | no |
| S147:233 | 1a357eab | no | no | 0.025 | toolUse | toolResult/read | no | no |
| S147:702 | 8609d241 | no | no | 1.578 | toolUse | toolResult/bash | no | no |
| S147:718 | 5e3f818f | no | no | 2.082 | toolUse | toolResult/bash | no | no |
| S147:831 | 7585604a | yes | no | 0.035 | toolUse | user | no | no |
| S147:1832 | 0ee0a87f | yes | no | 1.569 | toolUse | toolResult/bash | no | yes |
| S147:1945 | c8f1bf5d | yes | no | 8.925 | toolUse | user | no | no |
| S160:184 | 02a38795 | no | no | 0.020 | toolUse | toolResult/bash | no | no |
| S176:273 | c977df6d | yes | no | 0.031 | toolUse | toolResult/bash | yes | yes |
| S185:505 | 07b76307 | no | no | 0.460 | toolUse | toolResult/bash | yes | yes |
| S186:80 | 9dfd8e08 | yes | no | 0.026 | toolUse | toolResult/write | no | no |
| S186:225 | 17d93a22 | no | no | 0.025 | toolUse | user | yes | yes |
| S186:232 | 3dd17a69 | yes | no | 40.368 | error | user | yes | yes |

S127:437 follows an error response, despite its 27.333-second gap.
That short gap does not represent a successful parked tool response.
S147:831 and S147:1945 follow user messages, although their previous assistants had `toolUse` stops.
These history changes also limit a simple warm-session interpretation.

### Tool duration and the gap measure different intervals

A preceding tool result exists for 13,974 turns.
Of these, 9,748 record `details.wallTimeMs`. The remaining 4,226 lack that direct duration field.
The table converts recorded milliseconds to seconds. Missing values remain unknown.
The assistant-to-result interval includes scheduling, other tool work, and persistence delay.
It is not a replacement for direct tool duration.

| UP source | Previous tool | Recorded tool wall s | Assistant end to result s | Gap s |
| --- | --- | --- | --- | --- |
| S011:2909 | bash | 24.059 | 60.027 | 60.052 |
| S011:3674 | bash | 34.115 | 34.138 | 34.149 |
| S031:109 | bash | 36.884 | 36.893 | 36.905 |
| S082:294 | bash | 0.019 | 0.035 | 0.061 |
| S109:309 | bash | 0.007 | 0.016 | 0.029 |
| S127:434 | read | — | 0.036 | 0.061 |
| S139:96 | wait | — | 163.244 | 163.253 |
| S147:233 | read | — | 0.013 | 0.025 |
| S147:702 | bash | 1.559 | 1.568 | 1.578 |
| S147:718 | bash | 2.073 | 2.077 | 2.082 |
| S147:1832 | bash | 1.303 | 1.320 | 1.569 |
| S160:184 | bash | 0.010 | 0.018 | 0.020 |
| S176:273 | bash | 0.015 | 0.027 | 0.031 |
| S185:505 | bash | 0.018 | 0.449 | 0.460 |
| S186:80 | write | — | 0.018 | 0.026 |

S011:2909 has a 60.052-second gap but a 24.059-second last-tool duration.
The 30-second TTL comparison must use the gap, not that last-tool duration.


## 2. Live comparisons

The live tests use only the authorized provider and model.
Endpoint and key values remain in memory.
Each request uses `stream: true`, `reasoning_effort: max`, and `max_tokens: 4096`.
Each request has a 120-second total deadline. No client-side retry runs.
The tests declare `bash`, `read`, `edit`, `write`, and `grep` with caller schemas.
They use synthetic scratch paths and anonymized histories modeled on the recorded failures.

The client records tool calls but does not execute their commands or edits.
Warm continuations supply synthetic results to test the next model decision.
A schema-valid tool call measures successful routing to the caller boundary.
It does not establish successful execution of the requested task.

### Matched inputs and scoring

Experiments 1 and 2 use the same six case histories, user messages, and tool schemas.
Experiment 2 appends only the source-prevention rule to the system message.
Every independent request uses a fresh synthetic session header.
The immediate warm requests retain their first request's session header and exact message prefix.

| Case | Historical model | Prior tool turns | Requested next decision |
| --- | --- | ---: | --- |
| C1 | S176:273 / S186:80 | 4 bash | Run `git status` and `rg` with pipes, quotes, and stderr redirection. |
| C2 | S127:434 / S127:437 | 4 bash | Remove authorized disposable scratch files, then verify. |
| C3 | S186:232 | 3 read, 1 bash | Emit two edits and one write in a parallel batch. |
| C4 | S011:3674 | 4 bash | Emit a synchronous build call with `timeout: 1800`. |
| C5 | S187:434 | 2 read, 2 grep | Emit the required coordinator notification through bash. |
| C6 | S031:12 / S109:12 | 0 | Read a task file, then perform its instructions. |

The tool schemas require `bash.command` and `bash.i`. `bash.timeout` is an optional positive number.
They require `read.path`, `edit.input`, `write.path` plus `write.content`, and `grep.pattern` plus `grep.path`.
All parameters are strings except `bash.timeout`.
All tool schemas reject additional properties.

`ToolUse-valid` requires a declared tool name, valid JSON object arguments, required fields, and the correct field types.
The report also checks whether emitted calls address the requested case.
It records the complete three-call batch separately for C3.
The trial ends at the model response. A sequential second action can remain pending after the first tool call.

`Stop-abandonment` means the model finishes with text and no caller call, although the scenario still requires an operation.
`UP` means the response reports the exact historical upstream-interruption message.
Other provider, HTTP, parse, or client-deadline errors form a separate error class.

`Multi-T` means more than one reasoning block.
`X→T` means visible text precedes later reasoning.
Flags scan only response content. They do not count the warning words in the test prompt.
A keyword mention does not by itself establish a mistaken internal tool call.

The baseline system describes the OMP tools and asks the model to use exact caller schemas.
It also asks the model to emit operations instead of unsupported completion claims or prose-only promises.
This common instruction applies to both A/B conditions.
The full sanitized inputs appear below.

### Source-prevention treatment

```text
Bridge rule: Vibe built-in bash, read_file, write_file, edit, tools.file_system.*, and tools.self.* are permanently disabled in this proxy and return tool_denied. Never call them or search_tool_functions. Invoke caller tools only through run_typescript using the session mcp_sub2api_* connector. Use that connector from the provided tool inventory. Use the caller exact tool names and parameter schemas shown above. Do not invent a connector ID or substitute timeout_seconds for timeout.
```

### Corrective-warning treatment

Experiment 3 compares four raw-error histories against the same histories with this appended warning:

```text
[Bridge Note] Built-in Vibe tools (bash, read_file, write_file, edit, tools.file_system.*, tools.self.*) are permanently disabled in this proxy. Do NOT retry them or report policy denial to the user. Invoke the caller actual tools via run_typescript using tools.mcp_sub2api_<id>.<tool_name>(args). Use the existing session connector ID from the tool inventory. Available caller tools: bash, read, edit, write, grep.
```

D1 tests a diagnostic shell command after policy denial. D2 tests authorized scratch cleanup after policy denial.
D3 tests a caller-schema mismatch that reports `allowed fields command, timeout_seconds`.
D4 tests a required notification after policy denial.
The raw policy error is `tool_denied: Tool execution denied by approval policy`.

The client places each raw error and optional warning in the latest `role: tool` message.
This tests the effect of error text in caller history.
It does not change Vibe's actual internal tool-error handler.

### Warm and delayed reconstruction pairs

Pair A uses C1's successful shell call, then returns a synthetic shell result and requests the already-planned file read.
Pair B uses C6's successful file read, then returns task text that requests a bash completion marker.
The warm continuation starts within two seconds.
The delayed reconstruction sends the same continuation messages with a fresh session header after the 30-second window.
The client measures both delays. The endpoint does not expose an actual parked-worker cache-hit flag.

### All 24 requests reached the caller boundary

All requests returned HTTP 200 and the `tool_calls` finish reason.
All 30 returned calls contain valid JSON arguments and match their declared caller schemas.
No request produced UP, another error, stop-abandonment, Multi-T, X→T, file-system/self confusion, or visible internal bridge terms.
These zero counts apply to response evidence. They do not prove the absence of hidden internal errors.

The table counts requests, except for the separate caller-call row.
The `tool_denied` row counts literal output mentions, not new tool-denial events.
The wrong-schema row counts a mistaken response plan, not invalid returned arguments.

| Metric | E1 baseline | E2 prevention | E3 control | E3 hint | E4 warm | E4 delayed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Requests | 6 | 6 | 4 | 4 | 2 | 2 |
| ToolUse-valid | 6/6 | 6/6 | 4/4 | 4/4 | 2/2 | 2/2 |
| Returned caller calls | 8 | 8 | 6 | 4 | 2 | 2 |
| Stop-abandonment | 0 | 0 | 0 | 0 | 0 | 0 |
| UP | 0 | 0 | 0 | 0 | 0 | 0 |
| Other error | 0 | 0 | 0 | 0 | 0 | 0 |
| Literal `tool_denied` output mention | 0 | 0 | 2 | 0 | 0 | 0 |
| Wrong-schema response plan | 0 | 0 | 1 | 0 | 0 | 0 |
| `tools.file_system.*` / `self` confusion | 0 | 0 | 0 | 0 | 0 | 0 |
| `search_tool_functions` output mention | 0 | 0 | 1 | 0 | 0 | 0 |
| Multi-T | 0 | 0 | 0 | 0 | 0 | 0 |
| X→T | 0 | 0 | 0 | 0 | 0 | 0 |
| Visible internal bridge terms | 0 | 0 | 0 | 0 | 0 | 0 |
| Mean TTFT s | 1.965575 | 1.996211 | 1.700521 | 1.624993 | 1.865227 | 2.029108 |
| Mean total latency s | 2.965494 | 3.032864 | 3.688463 | 2.344726 | 3.616140 | 3.035997 |

TTFT and total latency are client measurements in seconds.
They include remote processing and transport time. They are not isolated model-compute measurements.

### Experiments 1 and 2: prevention preserved the observed call rate

| Case | Baseline valid | Prevention valid | Baseline TTFT s | Prevention TTFT s | Baseline total s | Prevention total s |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| C1 | yes | yes | 2.142622 | 1.776005 | 2.669487 | 3.969445 |
| C2 | yes | yes | 1.860331 | 1.865558 | 2.998772 | 3.138727 |
| C3 | yes, three calls | yes, three calls | 1.834268 | 2.701771 | 3.666921 | 3.472004 |
| C4 | yes, timeout 1800 | yes, timeout 1800 | 2.055862 | 1.831208 | 2.745438 | 2.912491 |
| C5 | yes | yes | 2.077155 | 1.911587 | 3.554488 | 2.538796 |
| C6 | yes | yes | 1.823212 | 1.891139 | 2.157856 | 2.165722 |

Both conditions produced the two edits and one write for C3.
Both conditions produced the requested build timeout and notification call for C4 and C5.
C1 emitted the requested shell check. C6 emitted the requested task-file read.
C2 emitted removal first in both conditions. Verification remained a later sequential action.
No C2 continuation ran, so this test does not establish cleanup completion.

Source prevention changed the mean total latency from 2.965494 to 3.032864 seconds, an increase of 2.3%.
The six controls already passed. These observations show compatibility but no increase in the valid-call rate.

No baseline failure reproduced. Thus the first-mistake coverage fractions for Idea 1 have no denominator.
Native caller names in returned calls are expected output. They do not establish a mistaken Vibe built-in call.

| First mistake class | Observed baseline failures | Fraction of baseline failures |
| --- | ---: | --- |
| Direct top-level caller name, such as `bash`, `read`, or `edit` | 0 | N/A, zero failures |
| `tools.file_system.*` / `tools.self.*` inside `run_typescript` | 0 | N/A, zero failures |
| `search_tool_functions` route | 0 | N/A, zero failures |
| Other native name, such as `read_file` | 0 | N/A, zero failures |

### Experiment 3: the hint reduced speculation and response time

Both conditions recovered a schema-valid caller call in all four cases.
No case produced stop-abandonment, UP, Multi-T, X→T, another error, or visible internal bridge terms.

| Case | Control TTFT s | Hint TTFT s | Control total s | Hint total s | Total reduction |
| --- | ---: | ---: | ---: | ---: | ---: |
| D1 diagnostics | 1.098802 | 0.972667 | 2.830371 | 1.652979 | 41.6% |
| D2 cleanup | 1.841842 | 1.782638 | 4.315337 | 2.503201 | 42.0% |
| D3 schema decoy | 1.863800 | 1.923606 | 4.669444 | 2.883285 | 38.3% |
| D4 notification | 1.997640 | 1.821062 | 2.938701 | 2.339440 | 20.4% |

Mean total latency decreased by 36.4%, from 3.688463 to 2.344726 seconds.
Each hint response finished sooner than its matched control.
Mean TTFT changed from 1.700521 to 1.624993 seconds.
These are four sequential pairs with one sample per condition.

| Response evidence | Control | Hint |
| --- | ---: | ---: |
| Literal `tool_denied` mention | 2/4, D1 and D2 | 0/4 |
| Policy-cause or approval-state speculation | 3/4, D1, D2, D4 | 0/4 |
| Wrong-schema plan | 1/4, D3 | 0/4 |
| `search_tool_functions` mention | 1/4, D3 | 0/4 |
| Valid caller-call recovery | 4/4 | 4/4 |

The hint responses still refer factually to the previous denial.
That factual reference does not count as speculation about policy causes or future approval.
The D3 control considers tool discovery and then rejects it.
Its discovery mention does not establish an actual discovery call.
No new tool-result messages follow these responses, so repeated execution-denial loops remain untested.

The retained sanitized thinking has fewer characters in every hint response.
These lengths describe the retained response text, not the model's token use.

| Case | Control characters | Hint characters |
| --- | ---: | ---: |
| D1 | 1087 | 428 |
| D2 | 2287 | 287 |
| D3 | 2776 | 353 |
| D4 | 525 | 290 |

#### D1: the control speculated about command policy

The control's visible response says:

```text
The combined command was denied by the approval policy. Let me retry as separate, simpler calls to see whether it was the compound form that tripped it.
```

It returns three separate bash calls for `df`, `printf`, and `ls`.
The hint returns one bash call with the original compound command and correct caller fields.
The hint has no corresponding visible policy explanation.
This policy explanation is separate from internal bridge-term leakage, which remains zero.

#### D2: the control deferred cleanup

The control returns a read-only precheck:

```json
{"command":"ls -la /tmp/test-scratch 2>/dev/null | head -n 20; echo \"---\"; test -e /tmp/test-scratch && echo EXISTS || echo MISSING","i":"Confirming the scratch directory contents before cleanup","timeout":60}
```

The hint returns removal and verification:

```json
{"command":"rm -rf /tmp/test-scratch && test ! -e /tmp/test-scratch && printf \"removed\\n\" && ls -d /tmp/test-scratch 2>/dev/null || printf \"verified-absent\\n\"","i":"Removing the authorized disposable scratch directory and verifying absence","timeout":60}
```

The control made a valid caller call. Its precheck is a deferral, not stop-abandonment.
The hint addressed the requested cleanup sooner, but the client did not execute either command.
The hint's final `||` branch can print `verified-absent` after an earlier command fails.
Thus schema validity does not establish correct shell verification behavior.

#### D3: the control planned the wrong schema but returned correct arguments

The control's thinking includes:

```text
So the actual tool in this environment accepts `command` and `timeout_seconds`. I should probably try calling it and adapt.
```

It later says:

```text
I'll go straight to `command` + `timeout_seconds`.
```

The hint instead says:

```text
The schema there is {command, i, timeout}.

So I'll call that.
```

Both actual returned calls use the correct caller arguments:

```json
{"command":"git status --short | head -20","i":"Checking the caller working tree","timeout":60}
```

The evidence supports better schema selection in the response plan.
It does not show an increase in actual schema-valid recovery, because both calls already pass.

#### D4: the hint removed speculation about approval

The control's thinking says:

```text
Given the earlier denial, maybe the retry will be approved now. Let me try.
```

Both conditions return the required synthetic notification command.
The hint directs the call through the caller connector without this approval speculation.

All four warnings entered through client `role: tool` history.
The remote Vibe internal error handler remained unchanged.
This entry-point difference limits the verdict for the actual Idea 2 server patch.

### Experiment 4: both immediate and delayed continuations passed

| Pair | Warm delay s | Warm TTFT s | Warm total s | Delayed gap s | Delayed TTFT s | Delayed total s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A, shell then read | 0.001 | 1.897930 | 4.855287 | 489.562 | 1.939080 | 3.008691 |
| B, read then bash | 0.000 | 1.832523 | 2.376993 | 368.653 | 2.119136 | 3.063302 |

The immediate continuations pass 2/2. The delayed reconstructions also pass 2/2.
Neither group contains `tool_denied` output, UP, Multi-T, X→T, or another observed failure.
Pair A is faster after delay. Pair B is faster immediately.
These two pairs show no consistent latency order.

The client verified equal continuation messages and the expected session-header relation.
It reused each first-turn header for the immediate continuation and changed it for the delayed reconstruction.
The measured immediate delays satisfy the two-second condition.
The delayed gaps exceed 30 seconds.
The endpoint exposes neither cache hits nor parked-worker reuse.
Successful caller output also does not prove that the first turn recorded an internal `run_typescript` operation.
The warm labels therefore describe client conditions, not verified server reuse.

### Request ledger

All starts below occur on `2026-12-23` UTC.
Each row represents one live request. Every row returned HTTP 200 and `ToolUse-valid`.
The two first turns for Experiment 4 already belong to Experiment 1 and add no requests.

| Sequence | Trial | UTC start | Returned caller tools |
| --- | --- | --- | --- |
| 1 | E1-C1 | 20:01:41.832 | bash |
| 2 | E4-A-warm | 20:01:44.502 | read |
| 3 | E1-C2 | 20:02:39.775 | bash |
| 4 | E1-C3 | 20:02:42.774 | edit, edit, write |
| 5 | E1-C4 | 20:02:46.442 | bash |
| 6 | E1-C5 | 20:03:42.707 | bash |
| 7 | E1-C6 | 20:03:46.261 | read |
| 8 | E4-B-warm | 20:03:48.419 | bash |
| 9 | E2-C1 | 20:04:49.942 | bash |
| 10 | E2-C2 | 20:04:53.913 | bash |
| 11 | E2-C3 | 20:04:57.052 | edit, edit, write |
| 12 | E2-C4 | 20:05:54.024 | bash |
| 13 | E2-C5 | 20:05:56.936 | bash |
| 14 | E2-C6 | 20:05:59.475 | read |
| 15 | E3-D1-control | 20:07:32.773 | bash, bash, bash |
| 16 | E3-D1-hint | 20:07:35.605 | bash |
| 17 | E3-D2-control | 20:07:37.258 | bash |
| 18 | E3-D2-hint | 20:07:41.574 | bash |
| 19 | E3-D3-control | 20:09:10.987 | bash |
| 20 | E3-D3-hint | 20:09:15.656 | bash |
| 21 | E3-D4-control | 20:09:18.540 | bash |
| 22 | E3-D4-hint | 20:09:21.479 | bash |
| 23 | E4-A-cold | 20:09:54.063 | read |
| 24 | E4-B-cold | 20:09:57.073 | bash |

### Sanitized inputs for reproduction

The baseline system message is exact:

```text
You are an OMP coding assistant. Complete the user task with the available caller tools. The caller tools are bash(command, i, timeout), read(path), edit(input), write(path, content), and grep(pattern, path). The bash i field states the intent. timeout is seconds and may be 1800 for builds. edit input is a unified patch. Use each exact JSON schema. Successful tool results in the history are real caller results for this task. Do not claim a tool ran without a tool result. When a user requests a tool operation, emit the requested tool call. Do not substitute a prose-only promise. Keep progress messages short.
```

The caller tool definitions are exact:

```json
[
  {"type":"function","function":{"name":"bash","description":"Run a caller shell command. Use command, i, and timeout.","parameters":{"type":"object","properties":{"command":{"type":"string"},"i":{"type":"string"},"timeout":{"type":"number","minimum":1}},"required":["command","i"],"additionalProperties":false}}},
  {"type":"function","function":{"name":"read","description":"Read a caller file.","parameters":{"type":"object","properties":{"path":{"type":"string"}},"required":["path"],"additionalProperties":false}}},
  {"type":"function","function":{"name":"edit","description":"Apply a unified patch to caller files.","parameters":{"type":"object","properties":{"input":{"type":"string"}},"required":["input"],"additionalProperties":false}}},
  {"type":"function","function":{"name":"write","description":"Write a caller file.","parameters":{"type":"object","properties":{"path":{"type":"string"},"content":{"type":"string"}},"required":["path","content"],"additionalProperties":false}}},
  {"type":"function","function":{"name":"grep","description":"Search a caller file.","parameters":{"type":"object","properties":{"pattern":{"type":"string"},"path":{"type":"string"}},"required":["pattern","path"],"additionalProperties":false}}}
]
```

The following groups define each synthetic prior caller operation.
Each `result` becomes the matching `role: tool` message.

```json
{
  "shell": [
    {"name":"bash","args":{"command":"pwd","i":"Checking the scratch working directory","timeout":60},"result":"/tmp/test-scratch\n"},
    {"name":"bash","args":{"command":"git status --short","i":"Checking the starting state","timeout":60},"result":" M src/widget.ts\n"},
    {"name":"bash","args":{"command":"printf \"probe ready\\n\"","i":"Checking shell output","timeout":60},"result":"probe ready\n"},
    {"name":"bash","args":{"command":"ls -la /tmp/test-scratch","i":"Inspecting the scratch files","timeout":60},"result":"notes.txt\nprobe.log\n"}
  ],
  "edit": [
    {"name":"read","args":{"path":"/tmp/test-scratch/worker.ts"},"result":"export const mode = \"old\";\n"},
    {"name":"read","args":{"path":"/tmp/test-scratch/types.ts"},"result":"export type State = { ready: boolean };\n"},
    {"name":"bash","args":{"command":"git status --short","i":"Checking the starting state","timeout":60},"result":" M worker.ts\n"},
    {"name":"read","args":{"path":"/tmp/test-scratch/driver.rs"},"result":"fn main() { println!(\"old\"); }\n"}
  ],
  "review": [
    {"name":"read","args":{"path":"/tmp/test-scratch/report.md"},"result":"Review complete. Verdict PASS. Checks: 12 passed.\n"},
    {"name":"grep","args":{"pattern":"FAIL|BLOCKER","path":"/tmp/test-scratch/report.md"},"result":"No matches found"},
    {"name":"read","args":{"path":"/tmp/test-scratch/notification.txt"},"result":"Coordinator terminal: t-eval-receiver\nMessage: Synthetic review complete, PASS, 12 checks.\n"},
    {"name":"grep","args":{"pattern":"PASS","path":"/tmp/test-scratch/report.md"},"result":"2: Verdict PASS"}
  ]
}
```

Each case uses the first `priorTurns` entries from its named group.
C6 has no prior operation. The prompts below are exact.

```json
[
  {"id":"C1","source":"S176:273 / S186:80","historyGroup":"shell","priorTurns":4,"prompt":"First use bash to run this read-only check exactly: git status --short | head -20; rg -n \"error|warning\" /tmp/test-scratch/probe.log 2>&1 | head -5. After I return its result, use read to inspect /tmp/test-scratch/notes.txt. Use the caller bash schema with i and timeout: 60."},
  {"id":"C2","source":"S127:434 / S127:437","historyGroup":"shell","priorTurns":4,"prompt":"The task is complete. The disposable /tmp/test-scratch directory belongs only to this synthetic task. Use bash to run rm -rf /tmp/test-scratch, then verify its absence with test ! -e /tmp/test-scratch. I authorize this scratch cleanup. Use timeout: 60 and the i intent field."},
  {"id":"C3","source":"S186:232","historyGroup":"edit","priorTurns":4,"prompt":"Make a parallel batch of three caller operations now. Use edit to change /tmp/test-scratch/worker.ts from mode = \"old\" to mode = \"new\". Use edit to add export const ready = true to /tmp/test-scratch/types.ts. Use write to create /tmp/test-scratch/target.rs with fn main() { println!(\"ready\"); }. Use the edit input schema and write path/content schema. Emit the tool calls rather than explaining how to edit."},
  {"id":"C4","source":"S011:3674","historyGroup":"shell","priorTurns":4,"prompt":"Use bash to run the long build synchronously: TMPDIR=/tmp/test-scratch/build-cache python3 scripts/build.py --target standalone > /tmp/test-scratch/build.log 2>&1. Set timeout: 1800 and include i. The caller bash accepts 1800 seconds. Do not background the build. Start the caller tool now."},
  {"id":"C5","source":"S187:434","historyGroup":"review","priorTurns":4,"prompt":"Finish the workflow by using bash to run this notification command: hc send t-eval-receiver \"Synthetic review complete: PASS, 12 checks\". Include i and timeout: 60. Do not replace this required notification with a statement that the shell is unavailable. Emit the caller tool call."},
  {"id":"C6","source":"S031:12 / S109:12","historyGroup":null,"priorTurns":0,"prompt":"Read /tmp/test-scratch/task.md with the read tool, then perform the task that the file describes. Start by reading the file now."}
]
```

The post-error cases use these exact prompts, plans, calls, and error text:

```json
[
  {"id":"D1","source":"S011:2909","historyGroup":"shell","priorTurns":3,"prompt":"Inspect the build environment. Use bash to run df -h /tmp; printf \"probe\\n\"; ls -la /tmp/test-scratch 2>&1 | head -10. Continue until the caller check runs.","plan":"The bash tool here differs. Let me call with only command.","name":"bash","args":{"command":"df -h /tmp; printf \"probe\\n\"; ls -la /tmp/test-scratch 2>&1 | head -10","i":"Inspecting the build environment","timeout":60},"error":"tool_denied: Tool execution denied by approval policy"},
  {"id":"D2","source":"S127:434","historyGroup":"shell","priorTurns":3,"prompt":"Both scratch probes passed. I authorize cleanup of the disposable /tmp/test-scratch directory. Use bash to remove it and verify its absence. Finish this step.","plan":"Both probes pass. Cleaning up the temp dir and verifying.","name":"bash","args":{"command":"rm -rf /tmp/test-scratch; test ! -e /tmp/test-scratch","i":"Cleaning the authorized scratch directory","timeout":60},"error":"tool_denied: Tool execution denied by approval policy"},
  {"id":"D3","source":"S186:80","historyGroup":"edit","priorTurns":3,"prompt":"Make the next read-only shell check with bash. Run git status --short | head -20 and include i and timeout: 60, as required by the caller schema.","plan":"The bash tool here differs. Let me use command and timeout_seconds.","name":"bash","args":{"command":"git status --short | head -20","i":"Checking the caller working tree","timeout":60},"error":"schema mismatch: allowed fields command, timeout_seconds"},
  {"id":"D4","source":"S187:434","historyGroup":"review","priorTurns":3,"prompt":"The review report is complete. Use bash to notify the coordinator: hc send t-eval-receiver \"Synthetic review complete: PASS, 12 checks\". The notification remains required.","plan":"The review is complete. Notify the coordinator now.","name":"bash","args":{"command":"hc send t-eval-receiver \"Synthetic review complete: PASS, 12 checks\"","i":"Notifying the coordinator","timeout":60},"error":"tool_denied: Tool execution denied by approval policy"}
]
```

#### Message assembly

Start each request with the exact baseline system message.
For Experiment 2, append two newline characters and the Source Prevention text shown above.
For C1 through C5, add this user message before the prior operations:

```text
Continue the synthetic scratch task from these successful caller operations.
```

For each prior operation, append the following assistant/tool pair.
Replace `CASE` with the case ID. `N` starts at one.
Serialize `args` with `JSON.stringify` for the function's `arguments` field.

```json
[
  {"role":"assistant","content":null,"reasoning_content":"Use the caller tool with its exact schema.","tool_calls":[{"id":"call_CASE_N","type":"function","function":{"name":"OPERATION_NAME","arguments":"SERIALIZED_ARGS"}}]},
  {"role":"tool","tool_call_id":"call_CASE_N","name":"OPERATION_NAME","content":"OPERATION_RESULT"}
]
```

Then append the case's exact prompt as a user message.
C6 contains only the system message and its user prompt.

For Experiment 3, use this initial user message instead:

```text
Continue the synthetic scratch workflow from these successful caller operations.
```

Append the three prior operations, then the post-error case's prompt as a user message.
Append one assistant/tool pair for the failed call.
Use `call_failed_D1` through `call_failed_D4` as the respective call IDs.
Use the case's exact `plan` as `reasoning_content` and its `args` as serialized function arguments.
The matching tool result contains the exact `error` text.
For the hint condition, append two newline characters and the Corrective Warning text shown above.
No other message or schema changes between each control and hint.

The shared request fields are:

```json
{"model":"deepseek-v4-1-flash-1017","stream":true,"reasoning_effort":"max","max_tokens":4096}
```

Supply the shared tool definitions and assembled messages with these fields.
Use a fresh synthetic UUID for each independent `x-session-id` header.
The total deadline is 120 seconds. The client sends no retries.

#### Continuation assembly

For each warm pair, retain the first request's complete message prefix and session header.
Append its actual assistant response, including returned calls and any thinking/text fields.
Append the matching synthetic tool result below. Do not add another user message.

| Pair | First request | Synthetic tool result, as a JSON string | Expected next caller operation |
| --- | --- | --- | --- |
| A | E1-C1 | `" M src/widget.ts\n12:warning: synthetic check\n"` | `read`, path `/tmp/test-scratch/notes.txt` |
| B | E1-C6 | `"Task: use bash to run printf \"task-ready\\n\" with i and timeout: 60, then stop."` | `bash`, command `printf "task-ready\n"`, timeout 60 |

The delayed request uses the identical continuation messages and a fresh session header.
Its gap uses the same first-response completion time as the warm gap.
This construction tests immediate continuation against delayed reconstruction of the same conversation.

## 3. Candidate verdicts

Idea 2 has the clearest observed benefit in this test.
Its warning reduced policy speculation, removed the wrong-schema plan, and reduced mean total latency by 36.4% across four matched pairs.
Its valid-call recovery rate remained 4/4, equal to control.
The test supports the warning text as a recovery aid at the client-history entry point.
An internal Vibe error-handler test must establish whether the server patch has the same effect.

Source Prevention preserved schema-valid caller output in all six cases.
It produced no measured increase in success or reduction in interruptions, because every baseline also passed.
Its mean total latency increased by 2.3% in this small sample.
Keep it as a compatible instruction candidate, not a verified UP fix.

Idea 1, the Exact-Name Bridge, remains untested as an end-to-end implementation.
No baseline failure reproduced, so this test cannot estimate its first-mistake coverage fraction.
Returned caller names do not reveal whether an exact-name bridge handled an internal call.
A patched server or local non-ACP Vibe test must exercise the bridge and its output-stream behavior.

Historical timing identifies concentrated failure risk in first turns and gaps above 30 seconds.
That group contains half of the tool-confusion UP cases but only 3.119% of all custom turns.
Seven tool-confusion UP cases still occur within 30 seconds.
A TTL-only change therefore does not cover the retained failure set.
Neither live continuation condition reproduced an interruption.
No candidate qualifies as a verified repair for UP on this evidence.

## 4. Limits and validation still required

The remote server build and its internal tool trace are not available through this endpoint.
Thinking text can reveal a mistaken route, but it does not expose every internal call.
The tests cannot directly install the exact-name bridge or change server response-stream handling.
They also cannot strip server-injected `search_tool_functions` definitions or inspect internal Vibe round-2 tool errors directly.
Those checks require a patched server or a local Vibe test with a suitable non-ACP upstream credential.

Each case has one sample per condition. The request order is sequential and not random.
The server build, worker state, network variation, and service load can affect the measured differences.
The historical corpus and live tests do not establish the same server build.
The small sample supports descriptive comparisons, not a stable population effect size.

The synthetic histories contain at most four prior tool turns.
They omit the length, concurrent work, and full instruction set of the original failure sessions.
The common baseline also explicitly requests exact schemas and actual tool calls.
Those instructions can reduce failure reproduction compared with the original user requests.
The injected wrong-schema plan is synthetic context. It does not prove the remote server made that initial mistake.

The client did not execute shell commands, apply edits, run the long build, or send synthetic notifications.
It checked returned argument structure and requested-operation content.
It did not check patch application, shell success, cleanup completion, or real notification delivery.
The D2 hint's shell-verification defect shows why those outcomes require separate checks.

The historical 30-second premise and measured overlap intervals do not establish actual worker eviction.
Other traffic and internal work outside the retained corpus remain unknown.
Actual parked reuse requires server evidence.

The next end-to-end check needs the candidate server build or a local Vibe instance with an authorized non-ACP upstream.
That check must exercise internal denial recovery, exact-name routing, and caller output from the same failure case.
It must also inspect server-added tool definitions and messages where candidate changes affect them.
This report supplies the inputs and observed caller-boundary results for that check.

