# Research: ACP bridge and corrective hint wire facts

- Query: Verify the wire contracts for a caller-tool fallback bridge and a corrective hint after native-tool failures.
- Scope: Mixed. Plugin source, Vibe 3.2.0 source, and pinned dependency source.
- Date: 2026-12-24, Asia/Shanghai.
- Active task: `.trellis/tasks/12-24-mistral-interrupt-tool-audit`.

## Findings

### Prefer the bridge for valid caller calls and use hints for native failures

The response bridge can recover direct calls that exactly match a declared caller tool and its argument schema.
It must collect complete call arguments and use the active session's MCP name map.
Use an explicit `async function main()` wrapper for generated programs.
One concurrent program can preserve a batch of independent caller calls.

Corrective hints can address native calls inside `run_typescript`, which a top-level response bridge does not rewrite.
The request body loses Vibe's typed tool outcome.
Match a result to its assistant call and parse its error structure before deciding whether to add a hint.
An unrestricted text search for `tool_denied` cannot distinguish a native failure from caller output.
For a strict guarantee against false triggers, use trusted runtime outcome and operation provenance.

### Source versions and citation keys

| Key | Source |
| --- | --- |
| P3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`, commit `63031facf40c55e688a5d408c5c561d25e99d54f`. |
| P4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch`, same commit. |
| U | Sub2API `v0.2.32`, commit `998890b2d8841464191cea06a297b27d39adb2f6`, with the six current plugin patches. |
| V | Vibe `v3.2.0`, commit `4f1f29beb9586757b1015728913f842bfb1f9def`. |
| S | Python SDK `mistralai==3.5.0`, pinned at `V:pyproject.toml:76` and `V:uv.lock:1279`. |
| D | `deno_ast==0.53.3`, pinned at `V:harness/core/Cargo.lock:496`. |
| W | `swc_ecma_parser==27.0.7`, pinned at `V:harness/core/Cargo.lock:2826`. |

`U:` and `V:` paths start at their repository roots.
`S:`, `D:`, and `W:` paths start at their package roots.
The earlier temporary U and V checkouts already reside in system Trash.
This round read those checkouts without restoring them or creating another checkout.
Dependency archives were read in memory.

External sources:

- [Vibe 3.2.0 source](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).
- [Sub2API base source](https://github.com/Wei-Shaw/sub2api/tree/998890b2d8841464191cea06a297b27d39adb2f6).
- [Mistral SDK 3.5.0 distribution](https://pypi.org/project/mistralai/3.5.0/).
- [deno_ast 0.53.3 source archive](https://static.crates.io/crates/deno_ast/deno_ast-0.53.3.crate).
- [SWC parser 27.0.7 source archive](https://static.crates.io/crates/swc_ecma_parser/swc_ecma_parser-27.0.7.crate).

The main files are:

| Files | Purpose |
| --- | --- |
| `U:backend/internal/service/mistral_acp_egress.go` | Request filtering and upstream response relay. |
| `U:backend/internal/service/mistral_acp_mcp.go` | Session name map, caller handoff, and batch admission. |
| `U:backend/internal/service/mistral_acp_runtime.go` | Session state, custom prompt, and runtime updates. |
| `U:backend/internal/service/mistral_acp.go` | Caller instructions and prepared upstream headers. |
| `U:backend/internal/service/mistral_http.go` | Direct HTTP metadata and header rules. |
| `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py` | Provider messages, SDK input, and streamed call assembly. |
| `V:harness/core/src/core/tools/result.rs` | Model-visible error content. |
| `V:harness/core/src/core/tools/execution/batch.rs` | Original call identity and result messages. |
| `V:harness/core/src/core/features/programmatic_tool_calling/` | Program schema, execution, and nested errors. |
| `V:harness/core/src/core/prompt/system.rs` | Ordered system sections. |
| `V:vibe/app_server/_completion_attribution.py` | Actual ACP request attribution. |

### 1. Round 2 keeps call identity but removes the typed outcome

#### Common assistant and tool fields

Vibe serializes an assistant call as:

```json
{
  "role": "assistant",
  "content": null,
  "tool_calls": [{
    "id": "callA1234",
    "type": "function",
    "function": {"name": "bash", "arguments": "{\"command\":\"pwd\",\"timeout_seconds\":1}"}
  }]
}
```

This example omits optional assistant text and reasoning.
Those fields can coexist with calls.
The ID is illustrative. Vibe does not impose a nine-character limit here.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:576`, `:604`, and `:696`.

Valid object arguments retain their original JSON string.
Invalid JSON or a non-object argument replays as `{}` instead.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/protocol.py:855`.

The corresponding result has four wire fields:

```json
{"role":"tool","tool_call_id":"callA1234","name":"bash","content":"<model-visible result text>"}
```

Core copies the original model call's ID and name into that result.
See `V:harness/core/src/core/tools/execution/batch.rs:734`.
The Mistral adapter sends `role`, `tool_call_id`, `name`, and `content` only.
It does not send Core's `outcome`, `isError`, or the original typed `ProtocolError` as separate fields.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:612`.

For text-only results, `content` is a string.
The adapter joins multiple text blocks with two newlines.
Results with images use content blocks instead.
See the same file at `:649` and `:665`.
The examples below show decoded JSON values. Object key order is not significant.

#### A. Direct bash with an extra i field

Assume the call contains `command`, valid `timeout_seconds`, and only one invalid extra field, `i`.
Assume bash descriptions remain disabled, as in the generated plugin configuration.
The next assistant entry retains this call:

```json
{"id":"callA1234","type":"function","function":{"name":"bash","arguments":"{\"command\":\"pwd\",\"timeout_seconds\":1,\"i\":true}"}}
```

The next tool entry has `name: "bash"` and the same `tool_call_id`.
Its `content` string contains this JSON object:

```json
{
  "result": {
    "type": "error",
    "error": {
      "name": "InvalidToolCall",
      "message": "tool arguments do not satisfy the declared input schema: Additional properties are not allowed ('i' was unexpected). Allowed fields: command, timeout_seconds."
    }
  }
}
```

Native bash forbids unknown fields at `V:harness/core/src/core/features/file_system/mod.rs:155`.
Core validates native arguments before runtime execution at `V:harness/core/src/core/tools/resolved/mod.rs:145`.
The schema-error prefix comes from `V:harness/core/src/core/tools/arguments.rs:10`.
The error renderer adds allowed fields at `V:harness/core/src/core/helpers/schema_errors.rs:70`.
Its existing fixture establishes the additional-property wording at the same file's `:213`.
Core wraps the failure as `InvalidToolCall` at `V:harness/core/src/core/tools/result.rs:23`.

This example has one schema violation.
Different invalid values or several invalid fields can produce a different validation message.
Detection should use the JSON structure and stable prefix, not the whole example sentence.

#### B. Direct bash denied by the runtime

For valid native arguments, the runtime's default deny branch returns:

```json
{
  "result": {
    "type": "error",
    "error": {
      "name": "tool_denied",
      "message": "Tool execution denied by approval policy",
      "details": null
    }
  }
}
```

This object is the result's `content` string, not the outer tool message.
The outer message still has `name: "bash"` and the original call ID.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_local_actions.py:1800` and `:2561`.
The runtime result has no content blocks, so Core renders its error as JSON.
See `V:harness/core/src/core/tools/result.rs:93`.

A resolver or approval callback can supply another message while retaining the `tool_denied` code.
Core can also deny through `permission_denied` with its own text.
See `V:harness/core/src/core/tools/result.rs:45`.
Thus the exact default policy sentence is not a complete denial detector.

#### C. A native call inside run_typescript

Assume this program leaves the native denial uncaught:

```typescript
async function main() {
  return await tools.file_system.bash({command: 'pwd', timeout_seconds: 1});
}
```

The replayed assistant call has `function.name: "run_typescript"` and `arguments: "{\"code\":\"...\"}"`.
The result has `name: "run_typescript"` and that outer call's ID.
It has no separate provider `role: "tool"` entry named `file_system.bash`.
Core completes the outer call through `V:harness/core/src/core/tools/execution/batch.rs:734`.

The result text has this form:

```text
run_typescript failed: {"name":"ToolError","message":"Tool execution denied by approval policy","stack":"<runtime stack>","code":"tool_denied","tool":"tools.file_system.bash"}

Calls, in order:
tools.file_system.bash 1: failed, check effects
```

The stack value depends on the program and runtime.
The example shows one call, no logs, and no retained images.
For native edit, the `tool` field and summary name become `tools.file_system.edit`.

The nested result becomes a recorded rejection at `V:harness/core/src/core/features/programmatic_tool_calling/state.rs:198`.
V8 converts that rejection into `ToolError` at `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:1300`.
It records `name`, `message`, `stack`, `code`, and `tool` at the same file's `:1158`.
Null details and absent structured content do not become fields in this example.

Core adds the `run_typescript failed: ` prefix at `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:516`.
It adds the call summary at `:727`. The status labels come from `:620` and `:851`.

The program can catch a denial and return a normal value.
It can also use `Promise.allSettled` and return rejection records as successful output.
Those cases do not require the outer failure prefix.
See the caught-error fixture at `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:3076`.

#### A hint detector must use identity and error structure

For the generated plugin session, caller functions use MCP programmatic routes.
A matched top-level native `bash` result is therefore different from a caller `bash` result returned inside `run_typescript`.
Use these conditions:

1. Match the tool result's ID to the preceding assistant call with that ID.
2. Check that the result name agrees with the assistant function name.
3. For direct native calls, parse the entire JSON result and inspect `result.type` and `result.error.name`.
4. For `run_typescript`, require the exact failure prefix, then decode the first JSON value after it.
5. Require `name: "ToolError"`, an applicable denial code, and an exact known native `tool` path.
6. Exclude the active `tools.mcp_sub2api_...` namespace and normal caller results.
7. Apply a hint only to newly completed calls in the current step. Record handled IDs to avoid stale repeated hints.

The JSON decoder must permit the known summary and log suffix after the first error object.
A substring match across the complete history would trigger on ordinary grep output, quoted source, or old errors.
The plugin currently leaves `messages` unchanged at `P3:113`, `U:backend/internal/service/mistral_acp_egress.go:107`.

These structural conditions reject ordinary caller output that merely contains `tool_denied`.
They do not prove the origin of every possible `run_typescript` result.
A successful program can return text blocks that reproduce the same failure prefix and JSON.
Core accepts returned content blocks at `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:481`.

The provider serializer then drops the typed outcome.
A strict no-false-trigger requirement therefore needs trusted outcome and native-operation provenance keyed by call ID.
The current plugin records tool IDs and titles, but not those trusted outcomes, at `P3:1647`, `U:backend/internal/service/mistral_acp_runtime.go:903`.

### 2. Response bridging needs complete calls and the active MCP map

#### Exact run_typescript argument schema

```json
{
  "type": "object",
  "properties": {"code": {"type": "string"}},
  "required": ["code"],
  "additionalProperties": false
}
```

There is no `script`, `timeout`, `args`, or separate `input` field.
See `V:harness/core/src/core/features/programmatic_tool_calling/tools.rs:22` and `:42`.
Schema normalization removes the generated title and meta-schema.
See `V:harness/core/src/core/tools/schema.rs:8` and `:45`.
The execution path reads `code` and initializes its internal input to `{}`.
See `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:41`.

The bridge should generate this form after validating a complete caller argument object:

```json
{"code":"async function main() { return await tools.mcp_sub2api_SESSION.WIRE_NAME({\"command\":\"pwd\"}); }"}
```

`SESSION` and `WIRE_NAME` stand for names from the active session.
Use JSON serialization for the caller argument object and the outer `code` string.
Do not interpolate an unescaped model string as executable source.

#### Top-level await and return are different cases

Vibe documents an `async function main()` entry and calls it automatically.
See `V:harness/core/src/core/prompt/default_prompts.json:29`.
The runner places the transpiled source inside an `AsyncFunction`.
It appends a main-existence check and `return await main(input)`.
See `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:1828`.

Consequences:

| Program form | Source behavior |
| --- | --- |
| `async function main() { return await tools.G.F(args); }` | Supported entry. The runtime calls main. |
| `async function main() { return await Promise.all([...]); }` | Supported entry with concurrent tool operations. |
| Top-level `await tools.G.F(args)` without main | The async wrapper can await it. After it finishes, the appended check fails because main is absent. |
| Top-level `return await tools.G.F(args)` | The final JavaScript wrapper accepts an early return, which bypasses the appended main check. |
| Top-level `return await Promise.all([...])` | The same early-return behavior applies to a batch. |
| Main definition plus top-level `await main()` | Core removes the explicit call, so main runs once. |

The TypeScript front end needs separate attention for a top-level return.
Vibe calls `deno_ast::parse_program`, then transpiles, at `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:743`.
SWC emits a recoverable `ReturnNotAllowed` diagnostic for TypeScript at `W:src/parser/stmt.rs:74` and `W:src/syntax.rs:119`.
Deno retains recoverable diagnostics in the parsed result at `D:src/parsing.rs:194` and `:328`.
Its transpiler rejects a specific fatal-diagnostic list, which excludes `ReturnNotAllowed`.
See `D:src/transpiling/mod.rs:689` and `:839`.

This source chain permits these plain early-return snippets despite the documented main contract.

A memory-only Node probe used the extracted Vibe `AsyncFunction` constructor with stub tools.
Both early-return forms and the explicit main form returned values.
Bare await produced `run_typescript code must define async function main().` after the tool finished.
The probe checked the JavaScript wrapper, not the complete native TypeScript and V8 pipeline.
Use the explicit main form for the bridge because it follows Vibe's stated contract and existing fixtures.
The main-once fixture covers `await main()` at `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:2027`.

#### Use the actual session map for special caller names

`acpIdentifier` replaces characters outside ASCII letters, digits, and underscore.
It also prefixes names that start with a digit.
See `P3:430`, `U:backend/internal/service/mistral_acp_mcp.go:101`.
Dots and hyphens therefore do not remain member separators in the MCP wire name.
The full mapper handles truncation and collisions with stable suffixes.
See `P3:460`, `U:backend/internal/service/mistral_acp_mcp.go:131`.

Use the inverse of the session's `mcpTools[wireName] = originalName` map.
Use `mcp_` plus that session's `mcpAlias` as the group.
See `P3:509`, `P3:535`, and `U:backend/internal/service/mistral_acp_mcp.go:180`, `:206`.
Do not normalize each original name independently and assume it is unique.

Do not derive a replacement group from a new caller request UUID on a resumed session.
The map belongs to the session and initializes when the session is created.
See `P3:1973`, `U:backend/internal/service/mistral_acp_runtime.go:1229`.

#### Egress currently relays response bytes unchanged

The egress loop reads up to 32 KiB, scans complete `data:` lines for accounting, and detects `[DONE]`.
It writes the original read buffer to Vibe and flushes it.
It does not rebuild calls or normalize the response.
See `P3:265`, `P3:283`, `P3:301`, and `U:backend/internal/service/mistral_acp_egress.go:259`, `:277`, `:295`.
Its existing observer limits a line to 16 MiB.
An EOF before `[DONE]` records truncation at `P3:314`, `U:backend/internal/service/mistral_acp_egress.go:308`.

A response bridge therefore needs an SSE transformation path.
It must collect a candidate call's name and complete JSON arguments before emitting the replacement arguments.
It must also preserve unrelated text, reasoning, usage, terminal events, and nonmatching calls.
If native fragments already reached Vibe, later fragments cannot retract them.
Treat top-level `run_typescript` and `search_tool_functions` as Vibe operations, even if a caller declares a function with the same name.
Otherwise, a name-only bridge could wrap a valid program call again.

#### Adapter tolerance differs from SDK validation

Vibe passes SSE through `mistralai.client` SDK models before its call collector.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:210`.
The SDK requires these chunk fields:

| Level | Fields and defaults | Source |
| --- | --- | --- |
| Completion chunk | Required `id`, `model`, `choices`. | `S:mistralai/client/models/completionchunk.py:24` |
| Choice | Required `index`, `delta`, and nullable `finish_reason`. Send `finish_reason: null` on intermediate choices. | `S:mistralai/client/models/completionresponsestreamchoice.py:43` |
| Tool-call delta | Required `function`. Optional `id`, `type`, and `index` default to `"null"`, `"function"`, and `0`. | `S:mistralai/client/models/toolcall.py:18` |
| Function | Required `name` and `arguments`. Arguments can be a string or object in the SDK model. | `S:mistralai/client/models/functioncall.py:20` |

The collector then applies these rules:

- It uses an integer call `index` as the assembly key.
- It ignores ID value `"null"` and merges other ID fragments.
- It appends every nonempty name fragment.
- It appends argument fragments only when they are strings.
- It ignores the call's `type` field.
- It drops calls whose assembled name is empty.
- It substitutes `tool_call_<index>` for a missing ID and `{}` for empty arguments.

See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:752` and `:783`.
The collector's raw-object fallback uses a new index when no integer exists.
The SDK normally supplies default index zero first, so omitting indexes can merge separate calls.
Use explicit stable indexes on every fragment.
Do not repeat a complete function name on each argument fragment, because the collector concatenates it.
For continuation fragments, send `function.name: ""` and string argument fragments to satisfy both layers.

The SDK permits an argument object, but this streaming collector does not collect it.
Use a JSON string for streamed `function.arguments`.
Neither the SDK's ID field nor Vibe's collector requires a nine-character ID.
The plugin separately creates nine-character caller handoff IDs at `P3:379`, `U:backend/internal/service/mistral_acp_mcp.go:50`.
Those IDs belong to the later MCP handoff, not to the rewritten outer `run_typescript` call.

Vibe requires some finish reason when `emits_finish_reason` is true.
It can repair a non-length finish to `tool_call` when valid calls exist.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:393` and `:405`.
The repair keeps `length` because Core must treat a cut-off call differently.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/_tool_call_finish.py:74`.

Emit `finish_reason: "tool_calls"` for a complete rewritten call batch and retain `[DONE]` for the egress observer.
Do not convert a truncated argument stream into a complete call.

#### One program and several programs can both reach the MCP batch

Within one program, `Promise.all` starts independent operations before it awaits their results.
Core creates a pending external operation for each one.
See `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:335`.
Several top-level `run_typescript` calls also work. Each has an independent execution frame.
See the existing fixture at the same file's `:1658`.

The plugin does not batch by outer `run_typescript` ID.
It batches incoming session MCP `tools/call` requests.
Its quiet window is 60 ms, with a 150 ms batch deadline.
See `P3:348`, `P3:562`, and `U:backend/internal/service/mistral_acp_mcp.go:19`, `:233`.
Calls that arrive before the batch freezes can join it, regardless of their outer program.
Timing alone does not guarantee that several separate programs form one batch.

With `parallel_tool_calls=false`, the plugin sets `singleCall=true`.
The first admitted MCP call freezes immediately.
A second pending or frozen call receives this MCP failure:

```json
{"content":[{"type":"text","text":"parallel_tool_calls is false; wait for previous tool call before invoking another"}],"isError":true}
```

See `P3:358`, `P3:515`, `P3:566`, `P3:717`, and `U:backend/internal/service/mistral_acp_mcp.go:29`, `:186`, `:237`, `:388`.
This rule applies to concurrent calls inside one program and calls from separate programs.
Vibe's physical provider request still sets `parallel_tool_calls=true` when it includes tools.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:189`.
The caller's false value is therefore a plugin MCP admission rule, not a physical provider limit.

A frozen batch ends the caller step while Vibe awaits results.
See `P3:1848`, `U:backend/internal/service/mistral_acp_runtime.go:1104`.
On resumption, the plugin replies to those pending calls with caller results.
See `P3:626`, `U:backend/internal/service/mistral_acp_mcp.go:297`.
A bridge should not silently discard additional model calls when caller parallelism is false.
It needs an explicit handling rule for that invalid batch.

### 3. The final connector inventory follows the caller catalog

#### Ordered messages[0] structure

For this generated plugin session, the system content has this order:

```text
Vibe stock introduction and discovery pointer

## Autonomy and initiative
<Vibe stock autonomy text>

## Using tool functions via run_typescript
<Vibe best_match -> details -> run_typescript guidance>

## Current time
<Vibe current-time guidance>

## Use-case instructions
<incoming caller system and developer text>
<sub2api_tool_catalog>
<plugin instruction: NEVER call search_tool_functions>
<plugin caller tool functions and full schemas>
</sub2api_tool_catalog>

### Searchable connector groups
- file_system
- self
- mcp_sub2api_<session suffix>
```

Core emits the generic prompt first, then use-case instructions, then nonempty catalogs.
See `V:harness/core/src/core/prompt/system.rs:60`, `:73`, `:89`, and `:150`.
The templates are at `V:harness/core/src/core/prompt/default_prompts.json:30`, `:31`, and `:33`.
Stock guidance inserts the discovery pointer at `V:harness/core/src/core/prompt/guidance.rs:12` and `:72`.

The inventory lists filesystem, self, then provided programmatic groups.
See `V:harness/core/src/core/tools/resolved/program.rs:156`, `:171`, `:214`, and `:448`.
Group rendering adds one `- name` line at `V:harness/core/src/core/features/programmatic_tool_calling/prompt.rs:44`.

Catalog order is connectors, skills, knowledge folders, then plugins.
See `V:harness/core/src/core/features/catalogs.rs:43`.
The generated session has no configured skills, knowledge folders, or extra plugins.
Its native filesystem calls also have programmatic routes, so they need no direct-only inventory paragraph.
See `V:harness/core/src/core/tools/resolved/program.rs:128`.
Additional capabilities in a different deployment can add their corresponding sections.

The plugin writes caller instructions plus the MCP catalog as a custom prompt file.
See `P3:518`, `P3:2061`, and `U:backend/internal/service/mistral_acp_mcp.go:189`, `U:backend/internal/service/mistral_acp_runtime.go:1317`.
Vibe selects that profile prompt as its use-case base at `V:vibe/app_server/_runtime.py:2301`.
It uses the supplied base instead of its normal product behavior and surface prompt at the same file's `:439`.
The generated plugin config disables project context and commit signatures at `P3:1184`, `U:backend/internal/service/mistral_acp_runtime.go:440`.

The Mistral adapter sends this generated system content as one `role: "system"` string.
It does not create another developer message for the plugin catalog.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:568`.
The generic stock discovery guidance appears before the caller catalog, and the conflicting searchable inventory appears after it.
Egress currently filters `tools` only and preserves that order.
See `P3:113`, `P3:205`, and `U:backend/internal/service/mistral_acp_egress.go:107`, `:199`.

#### ACP forwards actual Vibe headers and metadata

Vibe sets `User-Agent: mistral-client-python/Mistral-Vibe/3.2.0` for its Mistral backend unless provider headers already set a user agent.
See `V:vibe/utils/http.py:517` and `:532`, with application at `V:vibe/app_server/_runtime.py:2520`.
The runtime adds `x-affinity` from the session-family identity.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_runtime_config.py:614`.
For this session without subagents, that identity is its Vibe session ID.
See `V:vibe/app_server/_unified_harness_backend_adapter.py:14787`.

Egress checks incoming `X-Affinity` against the active session ID before admitting a request.
See `P3:2367`, `U:backend/internal/service/mistral_acp_runtime.go:1623`.

It copies incoming headers except its hop-by-hop and forwarding denylist.
It then applies prepared headers and account overrides already stored in `turn.headers`.
Finally, it sets the real upstream authorization.
See `P3:211`, `P3:221`, `P3:224`, and `U:backend/internal/service/mistral_acp_egress.go:205`, `:215`, `:218`.
Prepared headers can therefore replace the Vibe user agent or affinity header.
See preparation at `P4:805`, `U:backend/internal/service/mistral_acp.go:772`.

The ACP body contains Vibe's real completion metadata.
Egress preserves it while filtering `tools`.
The source supplies these values and optional fields:

| Metadata field | ACP source value |
| --- | --- |
| `call_source`, `host_kind` | `vibe_code`, `local`. |
| `call_type` | `main_call` for agent iteration zero. `secondary_call` for later agent iterations and compaction. |
| `session_id`, optional `parent_session_id` | Vibe telemetry session identity. |
| `message_id` | Current Vibe user-message identity, when available. |
| `os`, `arch`, `os_version` | Runtime host platform values. |
| `version`, `agent_version` | `3.2.0`. |
| `agent_entrypoint` | `acp`. |
| `client_name`, `client_version` | `sub2api`, `1`, from the plugin's ACP initialize message. |
| Optional `terminal_emulator`, `user_plan` | Included when their source supplies them. |

See `V:vibe/app_server/_completion_attribution.py:34` and `:70`.
The attribution converts non-null metadata values to strings.
See platform and request fields at `V:vibe/core/telemetry/build_metadata.py:65` and `V:vibe/core/telemetry/types.py:118`.

ACP selects the client entrypoint at `V:vibe/acp/agent.py:828`.
Launch fields come from `V:vibe/app_server/_launch_context.py:18`.
The plugin supplies its client identity at `P3:804`, `U:backend/internal/service/mistral_acp_runtime.go:60`.
The physical adapter inserts metadata at `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:185`.

#### Direct vibe_http synthesizes different Vibe attribution

The direct path does not use the ACP metadata builder.
It removes reserved Vibe metadata keys, keeps other caller metadata, then adds its own values for `vibe_http`.
See `P4:1867`, `U:backend/internal/service/mistral_http.go:679`.

| Metadata field | Direct vibe_http value |
| --- | --- |
| `call_source`, `host_kind` | `vibe_code`, `local`. |
| `os`, `arch` | Go host values, with the explicit architecture conversions in source. |
| `version`, `agent_version`, `client_version` | `3.2.0`. |
| `agent_entrypoint`, `client_name` | `cli`, `vibe_rs`. |
| `call_type` | `secondary_call` when the normalized final message has role tool. Otherwise `main_call`. |
| `session_id` | Plugin-derived caller affinity. |

See `P4:1226`, `P4:1878`, and `U:backend/internal/service/mistral_http.go:38`, `:690`.
This fixed direct metadata does not add Vibe's `os_version` or `message_id` itself.
Other caller metadata can still contain those fields because they are outside the reserved replacement list.

The direct path uses the supplied user agent, or the Vibe 3.2.0 user agent when it is absent.
See `P4:1993`, `U:backend/internal/service/mistral_http.go:805`.
It sets `X-Affinity`, `Content-Type`, authorization, and stream-dependent `Accept` itself.
It applies account header overrides afterward.
See `P4:2009`, `P4:2036`, and `U:backend/internal/service/mistral_http.go:821`, `:848`.
It also copies allowed prepared headers and incoming `Accept-Language`.

### Decision implications for Topic 1

Prefer the response bridge as the fallback for direct calls that satisfy the caller's declared contract.
It corrects that call before Vibe can route it to a native tool with the same name.
Preserve the complete argument object, the actual session map, caller parallelism, and complete SSE termination.
Use one explicit main program for a valid concurrent batch.

Keep corrective hints narrow and bounded to new native failures.
Use the existing caller catalog to state the correct namespace and argument schema.
Append the corrective note to the matched trailing `role: "tool"` result only, keeping Vibe's generated `messages[0]` and user messages unchanged.

This changes the outgoing provider request. It does not change Vibe's stored history or native routes.
A hint cannot repair an already invalid caller argument object or prove that a returned error string came from a native operation.
For a strict outcome guarantee, carry trusted runtime provenance to the hint decision.

These directions address different calls.
The top-level bridge does not parse or rewrite native calls embedded in arbitrary TypeScript.
A hint can guide the next model request after such a failure, but the model must still follow it.
Neither direction removes the conflicting generic guidance and native inventory from the initial prompt.

### Related specifications and verification

Relevant specifications are `.trellis/spec/plugins/mistral-provider.md:1` and `.trellis/spec/engineering/errors-and-logging.md:1`.
They require protocol isolation and preservation of the actual failure cause.
The existing plugin batch fixture covers caller handoff, resumption, and collision-safe names.
See `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go:568` and `:607`.
The Vibe fixtures establish independent program frames, caught tool failures, and one automatic main call.

This round ran the extracted JavaScript wrapper with stub tools in memory.
It did not run Vibe's native pipeline, a plugin build, or a provider request.
The wire examples derive from the pinned serializer and error construction paths.

## Caveats / Not Found

- No captured remote Round 2 request establishes the deployed runtime version or actual per-request header overrides.
- Error stacks, optional metadata, and caller tool schemas depend on the session.
- Vibe's provider tool message omits typed outcome and nested-operation provenance. General zero-false-trigger detection cannot use that body alone.
- The checkouts remain in system Trash. This round created no new temporary checkout.
