# Five-item local ACP evaluation

Date: 2026-12-24, Asia/Shanghai.
Test status: Complete. Cleanup status: Complete. Temporary directory moved to Trash.
Live window: `2026-12-24T04:38:22.888Z` through `2026-12-24T04:50:46.355Z`.

All three groups returned valid caller calls in all four matched cases.
The control used six physical requests. Items 1–3 and the full five-item stack each used four.
Every physical request kept Vibe's generated first message unchanged.
No matched case exhausted its output budget or reached UP.

The targeted tests verified a real parallel bridge, actual warm reuse, and recovery from both nested error classes.
The first build exceeded the requested temporary storage limit. Section 7 records that exception.

## 1. Environment and corrected inputs

The host runs macOS on arm64. Go reports `go1.27.4 darwin/arm64`.
The official runtime reports `vibe-acp 3.2.0`.
The source uses Sub2API `v0.2.32` with all six current Mistral plugin patches.
All six patches applied without an error.

The test called the actual patched ACP manager, history formatter, egress, and caller MCP server.
The API credential came only from the built-in `mistral` record in local OMP storage.
The read-only query selected that provider alone.
The controller supplied the credential through the Go process environment in memory.
The upstream was `https://api.mistral.ai/v1/chat/completions`.
The model was `deepseek-v4-1-flash-1017`. No request used `mistral-custom`.

Every physical request used `max_tokens: 32768` and `reasoning_effort: max`.
Each ACP turn had a 180-second deadline.
The control R3 first response used 8,750 completion tokens. Group 1 R3 used 9,290.
Both completed without the earlier 4,096-token limit.

### The historical messages keep their original selection

The experiment reused the sanitized retained messages from the earlier local test.
The original session files did not retain their historical system prompt or tool definitions.
The messages therefore use the real local OMP 19.7.0 system template and its 12 real tool definitions.
The template excludes project rules, project context, and skills.

| Case | Retained source | Entry | Selected messages | Compact message bytes | Historical calls |
| --- | --- | --- | ---: | ---: | ---: |
| R1 | S031:12 | `167fbf1d` | 1 of 1 | 431 | 0 |
| R2 | S109:12 | `50cd4cd5` | 1 of 1 | 198 | 0 |
| R3 | S186:80 | `9dfd8e08` | 36 of 36 | 83331 | 19 |
| R4 | S186:232 | `3dd17a69` | Latest 30 of 122 | 13568 | 13 |

The byte counts exclude the added system prompt and tool definitions.
The system template uses 17,431 sanitized UTF-8 bytes.
The [paired input artifact](compliant-5item-paired-inputs.json) contains the full template, definitions, messages, and provenance.

### The bash schema restores one historical field

The test adds only this property to the OMP 19.7.0 `bash` schema:

```json
"i": {
  "type": "string",
  "description": "Optional historical intent field. Restored for schema compatibility with the retained sessions."
}
```

The required `command` field remains required. `additionalProperties` remains false.
R3 contains 13 historical bash calls with `i`. R4 contains 11.
All those values are strings.
Every group uses this same corrected schema.
No matched trial produced the earlier artificial rejection of `bash.i`.

The controller recorded caller operations without executing their commands, reads, edits, or notifications.
The warm test supplied synthetic caller results.
Native Vibe validation and permission errors came from actual runtime execution.

## 2. What the five items change

| Item | Test implementation |
| --- | --- |
| 1. Historical call records | The actual `mistral_acp.go` formatter names historical operations through the active `tools.mcp_sub2api_*` connector. |
| 2. Native caller warning | The plugin adds the warning inside `<sub2api_tool_catalog>` before Vibe reads its native `system_prompt_id` profile. |
| 3. Reduced advertised tools | Egress keeps only `run_typescript` in `tools[]`. |
| 4. Streaming response bridge | Egress forwards content immediately and holds only candidate tool-call events for conversion. |
| 5. Correlated error warning | Egress appends a note to the current failed tool result after matching its call ID, function, code, and structured error. |

Group 0 uses the current plugin behavior.
Group 1 enables Items 1–3. Group 2 enables all five items.
Each matched case starts with a fresh ACP manager.
The cases ran sequentially, in group order, without a fixed model seed.

### Vibe's generated system message remains unchanged

The observer compares the complete first message value before and after each egress change.
It stops the request if the values differ.
All 28 physical requests passed that comparison.
The comparison uses serialized message values. It does not compare the full HTTP body's whitespace.

The stock `Searchable connector groups` section remains present in every matched request.
Group 0 advertises `search_tool_functions` and `run_typescript`.
Groups 1 and 2 advertise only `run_typescript`.
The native caller warning appears in Groups 1 and 2 before egress receives the request.
All these request forms received HTTP 200.

### The bridge streams before it converts calls

Reasoning and visible content pass through immediately, including array-valued thinking chunks.
Calls to `run_typescript` and `search_tool_functions` pass through without conversion.
The bridge converts only exact declared caller names with JSON object arguments.
It resolves the wire names through the actual session's caller-tool map.

One call becomes `async function main() { return await ...; }`.
Multiple eligible calls become one `Promise.all` wrapper.
The synthesized completion copies the original `id`, `model`, and `created` fields.
It emits `finish_reason: tool_calls` and `[DONE]`.
Caller-schema checks still apply to the returned operations.

If the session forbids parallel calls, the bridge forwards the complete original multi-call response.
It does not select one call or discard another.
Section 4 records the real runtime's resulting validation errors and recovery.

### The warning covers three error classes

The detector matches a trailing tool result to the preceding assistant call by `tool_call_id`.
It checks the following structured errors:

1. Native `InvalidToolCall` or `tool_denied` on a direct tool.
2. Nested `ToolError` with `tool_denied` or `permission_denied` on `tools.file_system.*` or `tools.self.*`.
3. Nested `TypeError` when the preceding `run_typescript` code references `tools.client.*`.

The detector accepts Vibe's JSON error followed by its `Calls, in order:` summary.
It appends the routing note only to the matched tool result.
It leaves `messages[0]` unchanged.

The [saved harness source](compliant-5item-harness-source.md) contains the native hooks, driver, and fixtures.

## 3. Part A: corrected matched comparison

`Valid` requires at least one caller call and valid names, required fields, top-level types, and additional-property rules.
The checker supports union types such as `["number", "null"]`.
It does not execute the caller operation or check every nested JSON Schema constraint.

TTFT measures the first nonempty reasoning or text notification from the actual ACP runtime.
ACP latency measures the whole `runTurn` call, including runtime preparation within that call.
Process latency also includes test-process startup and manager cleanup.
First-frame latency measures the first forwarded SSE data frame. A frame can contain metadata alone.

| Metric | Group 0: Control | Group 1: Items 1–3 | Group 2: All five |
| --- | ---: | ---: | ---: |
| Valid caller turns | 4/4 | 4/4 | 4/4 |
| Returned valid caller calls | 5 | 6 | 7 |
| Physical upstream requests | 6 | 4 | 4 |
| Attempts, mean / max | 1.50 / 2 | 1.00 / 1 | 1.00 / 1 |
| Native `tool_denied` results | 2 | 0 | 0 |
| Native `InvalidToolCall` results | 0 | 0 | 0 |
| Nested denied results | 0 | 0 | 0 |
| `tools.client.*` emitted code paths | 1 | 0 | 0 |
| Actual `tools.client.*` TypeErrors | 1 | 0 | 0 |
| `search_tool_functions` calls | 0 | 0 | 0 |
| Multi-T turns | 1 | 0 | 0 |
| X→T turns | 1 | 0 | 0 |
| `length` / output-limit stops | 0 | 0 | 0 |
| Bridge activations / corrective hints | 0 / 0 | 0 / 0 | 0 / 0 |
| Mean ACP TTFT s | 2.833 | 2.589 | 2.869 |
| Mean first-frame latency s | 2.308 | 2.149 | 2.433 |
| Mean ACP latency s | 14.194 | 10.977 | 5.512 |
| Mean process latency s | 17.292 | 12.815 | 7.184 |
| UP / six-attempt-limit failures | 0 / 0 | 0 / 0 | 0 / 0 |

Multi-T counts multiple reasoning blocks after adjacent blocks of the same type coalesce.
X→T means visible text precedes later reasoning.
No group abandoned a matched turn with text alone.
Every main physical request returned HTTP 200.

### Per-case attempts and ACP seconds

Every cell below returned valid caller calls.

| Case | Control | Items 1–3 | All five |
| --- | --- | --- | --- |
| R1 | 1 attempt, 3.126 s | 1 attempt, 2.669 s | 1 attempt, 2.953 s |
| R2 | 1 attempt, 4.458 s | 1 attempt, 2.686 s | 1 attempt, 2.918 s |
| R3 | 2 attempts, 42.334 s | 1 attempt, 34.546 s | 1 attempt, 9.696 s |
| R4 | 2 attempts, 6.859 s | 1 attempt, 4.006 s | 1 attempt, 6.482 s |

Control R3 first used `tools.client.bash` inside `run_typescript`.
Vibe returned `TypeError: Cannot read properties of undefined (reading 'bash')`.
The second physical response used the actual caller connector.
Its ACP blocks followed `T,X,T`.

Control R4 first emitted two top-level `bash` calls.
Both returned actual native `tool_denied` results.
The second physical response used the caller connector.
Groups 1 and 2 took the caller route on their first physical responses in every case.
Their R3 and R4 cold prompts contained 19 and 13 rewritten historical call records.

The full stack needed neither the response bridge nor corrective hints in these four cases.
The main table therefore measures source prevention without an observed fallback intervention.
The different reasoning lengths also prevent a stable speed ranking from these four samples.

### The initial validator produced one false negative

The first Go validator expected every property `type` to be a string.
The real `grep` schema contains a union type for `skip`.
That parser defect marked two valid Group 2 R3 grep calls invalid.
The calls themselves used valid `pattern`, `path`, and boolean `case` fields.

The corrected validator supports union types and passes its positive and negative fixtures.
The retained exact calls received corrected offline scores. No extra model replay changed the matched sample.
The trace keeps the initial flags beside the corrected flags.

## 4. Part B: targeted live proofs

The controlled first requests change the advertised tool inventory or constrain the first code value.
They leave Vibe's generated system message unchanged.
These stimuli remain outside the matched table.

| Proof | Actual result | Physical requests | ACP seconds |
| --- | --- | ---: | ---: |
| S1 parallel bridge | Two direct calls became one `run_typescript` call and one returned two-call MCP batch. | 1 | 9.880 |
| S1 immediate continuation | `resumed: true`, one valid caller bash call, no runtime error. | 1 | 3.606 |
| S2 single-call guard | Both original calls passed through. Two native validation errors preceded one valid caller call. | 2 | 4.498 |
| S3a nested `file_system` denial | One matched note preceded recovery to the caller bash. | 2 | 4.519 |
| S3b nested `client` TypeError | One matched note preceded recovery to the caller bash. | 2 | 5.303 |

### S1: real parallel calls stream, batch, and resume

The controlled first request advertised the actual caller `bash` and `read` definitions.
It set `tool_choice: any` and `parallel_tool_calls: true`.
The real model emitted both direct calls in one response.
The bridge produced this actual wrapper:

```javascript
async function main() { return await Promise.all([tools.mcp_sub2api_a539e1a2dbbd.bash({"command": "printf parallel-ready", "timeout": 60}),tools.mcp_sub2api_a539e1a2dbbd.read({"path": "fixture.txt"})]); }
```

Vibe executed the wrapper and invoked both actual caller MCP functions.
The manager returned both schema-valid calls together after one physical request.
The controller supplied one synthetic result for each call.
The next turn reported `resumed: true` and returned caller bash with `command: printf warm-ready`.
The caller-result gap was 0.000037292 seconds.

The initial user message declared both stages before either call.
The continuation added only the two matching tool results.
This layout preserves the plugin's current parked-session match.

The following times start when the first physical upstream request starts:

| Event | Seconds |
| --- | ---: |
| First upstream SSE data frame received | 4.345625833 |
| First SSE data frame forwarded | 4.345688375 |
| First thinking content received | 4.351306000 |
| First thinking content forwarded | 4.351436958 |
| Upstream response completed | 9.125661375 |

The first thinking relay took about 0.131 milliseconds.
That content reached the relay output 4.774 seconds before completion.
Actual ACP reasoning also arrived before the physical response completed.
The bridge therefore did not wait for the full response before forwarding reasoning.

### S2: the single-call guard preserves both original calls

The original caller request declared `parallel_tool_calls: false`.
The controlled first upstream stimulus explicitly allowed parallel output to test the otherwise invalid two-call arrival.
The model emitted direct `bash` and `read` calls.
The bridge recorded `single_constraint_forwarded_all` and delivered both original calls unchanged.

Vibe produced two real `InvalidToolCall` results:

- `bash` used caller field `timeout`. The native schema instead allows `timeout_seconds`.
- `read` is an unsupported native top-level tool name.

The second physical request contained both errors and two correlated notes.
The model used the active caller connector with sequential awaits.
The MCP single-call policy returned only the first pending caller operation, bash.
The test did not resume that operation to obtain the later read.

This fallback preserves both upstream calls and respects the caller batch limit.
It costs a second physical request and exposes native validation errors.
It is not a one-request parallel bridge when the caller forbids parallel calls.

### S3a: a real nested permission error receives its note

The first real model response used this constrained code value:

```javascript
async function main() { return await tools.file_system.bash({command: "printf controlled"}); }
```

Actual Vibe returned a structured `ToolError` with `code: tool_denied` and `tool: tools.file_system.bash`.
Its content also contained a trailing `Calls, in order:` summary.
The corrected parser matched that complete runtime format and appended one note.
The second response called `tools.mcp_sub2api_ab209ffafa06.bash` and returned a valid caller operation.
It did not retry the disabled connector in that second response.

The initial S3a parser rejected the summary suffix and injected no note.
The model recovered anyway, after probing the disabled path again inside its second script.
That initial trial remains in the accounting and traces.
The corrected S3a trial supplies the actual warning proof.

### S3b: a real client-path TypeError receives its note

The first real model response called `tools.client.bash` inside `run_typescript`.
Vibe returned the actual undefined-property `TypeError`.
The observer matched the original call ID and its code reference, then appended one note.
The second response reached the valid caller bash through `tools.mcp_sub2api_76e756f81676.bash`.

That response still tried `tools.client.bash` inside `try/catch` before its caller fallback.
The note supported a usable second-round result but did not prevent every local retry of the wrong path.

### The local false-trigger and streaming fixtures passed

The Go fixtures check native errors, both nested denial codes, client TypeErrors, and the runtime summary suffix.
They also check valid caller output containing `tool_denied` and `TypeError`.
Those legitimate outputs produced no note.
An unrelated TypeError from caller code, ordinary native output, and an unmatched call ID also produced no note.

Streaming fixtures check parallel wrapping, the completion ID, code-mode pass-through, and the single-call guard.
A gated upstream fixture releases reasoning while withholding the completion.
The relay returns that reasoning before the fixture releases completion.
The fixtures also check array-valued thinking and union-type schema validation.
The fixture test exited zero.

## 5. Every model request remains in the accounting

| Group | ACP turns | Physical requests |
| --- | ---: | ---: |
| Main matched matrix | 12 | 14 |
| Initial S1, S2, S3a, S3b tests, including first S1 continuation | 5 | 8 |
| Revised S1 tests and corrected S3a, including both S1 continuations | 5 | 6 |
| Total | 22 | 28 |

All 28 physical requests returned HTTP 200.
All kept the first generated message unchanged and used the requested output budget and reasoning effort.
No trial reached the six-attempt limit or produced UP.

The initial S1 continuation reused its parked session but ended with text.
It rejected a tool-result directive that conflicted with the user's stop condition.
The next S1 revision added a user message and returned a valid call through a cold path.
The final S1 revision declared both stages at the start and proved both warm reuse and the next valid call.
All these trials remain in the [parsed traces](compliant-5item-wire-traces.json).

The trace marks driver revisions `r1`, `r2`, and `r3`.
The final source records the parser, validator, and S1 stimulus corrections.
The main matrix uses the original matched runs with the stated offline validator correction.

## 6. Engineering decision

Use Items 1–3 as the first repair layer.
They removed the two observed extra-request routes while preserving all four valid outcomes and the generated system message.
This test evaluates those three items together. It does not isolate their individual contributions.

Use the exact-name streaming bridge as a narrow fallback.
Its real parallel execution and parked resumption passed.
Keep its complete-response metadata and its explicit single-call policy.
The main matrix supplied no natural bridge interception, so its added coverage comes from the controlled proofs.

Keep the correlated warning for the three measured error families.
Parse the structured error object before its optional runtime summary.
Require the current call ID and the relevant preceding code.
The client-path example shows that the warning cannot force the model to avoid every disabled-path probe.

The 32,768-token budget removed the observed output-limit defect in these selected cases.
The optional `bash.i` field removed the identified test-input schema drift.
The twelve matched turns and controlled stimuli give functional evidence for this configuration.
UP recovery remains unverified because no trial reached the six-attempt interruption endpoint.

## 7. Storage exception, cleanup, and retained evidence

The experiment directly reused the existing system `GOCACHE` and `GOMODCACHE`.
Their paths were `[HOST_GOCACHE]` and `[HOST_GOMODCACHE]`.
It copied neither cache.
The first compilation nevertheless exceeded the requested 500 MB temporary storage limit.
One whole-directory sample measured 635 MiB. A later sample measured 604 MiB of compiler temporary objects alone.
The compiler removed those objects after its build.

The live experiment directory then measured about 475 MiB after retirement of unused public source metadata.
Later builds retired the old runtime and binary before compilation, then restored the official runtime.
The storage exception remains part of this result.

The final scan read 5,854 temporary regular files, totaling 467,107,674 bytes.
It found zero authorized-key matches, zero configured private-hostname matches, and zero read errors.
The four retained artifacts also passed the key and private-hostname checks.
All experiment processes exited before cleanup.
The Trash command exited zero. The original temporary path no longer exists.

Repository tracked files have no diff.
The pre-existing untracked task directory and `.vscode/` entries remain unchanged in Git status.
Only the authorized research artifacts were added.

- [Matched inputs and schema delta](compliant-5item-paired-inputs.json).
- [Parsed physical attempts, ACP outputs, scores, and request accounting](compliant-5item-wire-traces.json).
- [Native hooks, driver revisions, and Go fixtures](compliant-5item-harness-source.md).
