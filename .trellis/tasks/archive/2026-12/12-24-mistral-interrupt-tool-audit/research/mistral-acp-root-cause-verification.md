# Research: ACP tool surface and stream idle timeout

- Query: Verify native tool visibility, available controls, silent-stream timeouts, and intermediate ACP output.
- Scope: Mixed. Static source verification and correlation with the existing OMP corpus report.
- Date: 2026-12-24, Asia/Shanghai.
- Active task: `.trellis/tasks/12-24-mistral-interrupt-tool-audit`.

## Findings

### The current source confirms two separate failure mechanisms

The ACP integration has a tool-surface conflict and a silent-output timeout exposure.
They can occur separately or in the same caller turn.
The preferred correction is to align the model tool surface with the caller MCP catalog first.
The stream also needs a bounded policy for active internal work that produces no caller text.

The four answers are:

1. Vibe creates native top-level filesystem tools, including `bash` with `command` and `timeout_seconds`.
   The plugin removes their schemas before the provider request.
   This filter already exists in `89c036a` and `9c9c9d4`.
   However, native programmatic groups, stock discovery guidance, and original caller tool names in cold history remain visible.
2. Vibe's normal config and agent controls do not remove the hardcoded Core filesystem and programmatic features.
   Core has suitable feature settings, but the Vibe app server does not expose them through this ACP path.
   Removing discovery from the provider `tools` array does not break `run_typescript` execution.
   It leaves conflicting guidance and callable native routes unless those surfaces also change.
3. Any complete SSE line resets the raw Chat idle timer, including a comment or blank line.
   ACP emits no periodic keepalive.
   Vibe suppresses pure tool-argument deltas from its provisional text/thought output.
   A tool argument stream can therefore remain active while the caller-facing pipe times out.
4. ACP immediately forwards intermediate text and reasoning unless a cold required-tool step withholds them.
   The plugin does not retain a round or final-output marker.
   Its three/six-attempt cap counts physical model requests, including useful retries and failed tool loops.

The OMP artifacts closely match the confirmed tool interfaces.
Per-request server evidence must select the attempt-cap, idle-timeout, or other termination branch.

### Sources and evidence terms

The citation keys follow `mistral-plugin-deep-dive-correlation.md:37`.

| Key | Source |
| --- | --- |
| P3 | `plugins/sub2api-mistral-provider/patches/0003-runtime-session.patch`, current plugin commit `63031facf40c55e688a5d408c5c561d25e99d54f`. |
| P4 | `plugins/sub2api-mistral-provider/patches/0004-gateway-forwarding.patch`, same commit. |
| U | Applied Sub2API `v0.2.32`, base commit `998890b2d8841464191cea06a297b27d39adb2f6`, with all six plugin patches. |
| V | Official Vibe `v3.2.0`, commit `4f1f29beb9586757b1015728913f842bfb1f9def`. |
| O | `.trellis/tasks/12-24-mistral-interrupt-tool-audit/research/omp-deep-dive-interrupts-and-tools.md`. |

`U:` and `V:` paths start at the respective repository roots.
Historical patch citations identify the plugin commit before the path.
The applied source and Vibe source used isolated temporary checkouts.

External references:

- [Sub2API source](https://github.com/Wei-Shaw/sub2api/tree/998890b2d8841464191cea06a297b27d39adb2f6).
- [Vibe source](https://github.com/mistralai/mistral-vibe/tree/4f1f29beb9586757b1015728913f842bfb1f9def).

The main source groups are:

| Files | Purpose |
| --- | --- |
| `U:backend/internal/service/mistral_acp_egress.go` | Provider request filter and physical requests. |
| `U:backend/internal/service/mistral_acp_mcp.go` | Caller tool catalog and MCP calls. |
| `U:backend/internal/service/mistral_acp.go` | Cold history, immediate output, and synthetic SSE. |
| `U:backend/internal/service/mistral_acp_runtime.go` | Runtime settings, updates, permission policy, and attempt cap. |
| `U:backend/internal/service/openai_gateway_chat_completions_raw.go` | Caller-facing stream reader and idle termination. |
| `U:backend/internal/service/openai_gateway_anthropic_native_pump.go` | Line arrival timer. |
| `V:vibe/app_server/_runtime.py` | Core settings and runtime permission modes. |
| `V:vibe/core/config/vibe_schema.py`, `V:vibe/core/agents/models.py` | User config and agent controls. |
| `V:harness/core/src/core/tools/resolved/` | Model tool schemas, programmatic functions, and connector inventory. |
| `V:harness/core/src/core/prompt/` | Generic guidance and prompt composition. |
| `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py` | Actual Mistral request fields and provider deltas. |
| `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_completion.py` | Provisional text/thought output. |

### OMP evidence supports hidden ACP tool activity

The dispatch reports tool-interface artifacts in 14 of 22 interrupted turns, or 63.6%.
The source report separately identifies 13 turns with policy-refusal narratives at `O:30`.
Those counts use different conditions.
The corpus contains 113 Multi-T turns, 135 X→T turns, and 25 literal `tool_denied` turns only on `mistral-custom`.
See `O:428` and `O:298`.

The comparison providers contain zero Multi-T, X→T, or literal `tool_denied` cases in the inspected corpus.
They differ in dates, tasks, settings, and ZCode model family.
See `O:408`.
This comparison supports an integration-specific mechanism but does not identify the configured Sub2API lane for each request.

The schema details are specific:

- `command` and `timeout_seconds` match Vibe's native shell schema.
  See `O:940` and `V:harness/core/src/core/features/file_system/mod.rs:157`.
- `file_system`, `self`, and `mcp_sub2api_<hex>` match Vibe's programmatic inventory.
  See `O:1086`, `O:1650`, and the inventory trace below.
- `file_path` in native `edit` differs from the caller's tool interface.
  See `O:1826` and `V:harness/core/src/core/features/file_system/mod.rs:135`.
- The cold-history imitation described at `O:1795` matches the plugin's literal `<tool_calls>` serialization.

These records preserve model statements and caller output.
They do not preserve the provider request schemas or internal tool-result frames.
The code below explains how the statements can arise even when egress removes a native top-level schema.

### 1. Vibe creates top-level bash, but all inspected plugin versions remove its schema

#### The source has three distinct tool surfaces

The app server always sets `file_system=FILE_SYSTEM` in this runtime path.
It also creates enabled programmatic settings with a 30,000 ms sleep limit.
See `V:vibe/app_server/_runtime.py:2350` and `:2372`.
`FILE_SYSTEM` explicitly enables filesystem tools at `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_file_tools.py:34`.

For the generated plugin session on Unix, the source produces this inventory:

| Surface | Complete relevant names | Source |
| --- | --- | --- |
| Vibe `tools[]` before egress | `search_tool_functions`, `run_typescript`, `read_file`, `write_file`, `edit`, `bash`. | `V:harness/core/src/core/tools/resolved/mod.rs:453`, `V:harness/core/src/core/tools/resolved/assembly.rs:234` |
| Programmatic filesystem functions | `tools.file_system.read_file`, `write_file`, `edit`, `bash`. | `V:harness/core/src/core/tools/resolved/program.rs:156`, `:331` |
| Programmatic self function | `tools.self.sleep`. | Same file, `:171`. `V:harness/core/src/core/tools/resolved/self_tools.rs:26` |
| Programmatic caller functions | `tools.mcp_sub2api_<hex>.<wire_name>` for every declared caller tool. Names and schemas depend on that request. | `P3:509`, `U:backend/internal/service/mistral_acp_mcp.go:180`. `V:harness/core/src/core/tools/resolved/program.rs:214` |
| Generated connector inventory | `file_system`, `self`, `mcp_sub2api_<hex>`. | `V:harness/core/src/core/tools/resolved/program.rs:448` |
| Provider `tools[]` after current egress, with caller tools | `search_tool_functions`, `run_typescript`. | `P3:138`, `U:backend/internal/service/mistral_acp_egress.go:132` |
| Provider `tools[]` without caller tools | The plugin removes `tools` and `tool_choice`. | `P3:129`, `U:backend/internal/service/mistral_acp_egress.go:123` |

Native shell naming follows the runtime platform.
Unix uses `bash`. Windows can use `git_bash` or `powershell`.
See `V:vibe/app_server/_runtime.py:211` and `:1998`.
The observed `bash` statements therefore match the Unix tool name or compatible shell source.

The plugin disables subagents, background processes, connectors, and extra plugins.
Its `sub2api_*` allowlist also excludes native skill tools from the Vibe ToolManager.
See `P3:1174`, `U:backend/internal/service/mistral_acp_runtime.go:430`, and `V:vibe/core/tools/manager.py:173`.
With no configured skills or other client tool groups, the six top-level names above are the relevant generated list.
`wait` requires external input, subagents, or background processes, so this session does not offer it.
See `V:harness/core/src/core/features/model_wait.rs:28`.

Native `bash` has `command` and `timeout_seconds`, with unknown fields forbidden.
The optional description field disappears when bash descriptions are disabled.
That feature defaults to false.
See `V:harness/core/src/core/features/file_system/mod.rs:155`, `:216`, and `V:vibe/core/config/vibe_schema.py:1260`.
Thus the observed two-field schema matches the source.

#### Egress did not recently start removing bash

The current filter accepts only `function.name == run_typescript` or `search_tool_functions`.
It edits the `tools` field and leaves `messages` unchanged.
See `P3:116`, `U:backend/internal/service/mistral_acp_egress.go:110`.

| Plugin revision | Filter evidence | Result |
| --- | --- | --- |
| `89c036a`, December 13 | `89c036a:patches/0003-runtime-session.patch:87`, `:109` | Keeps only the same two code-mode tools. Drops native bash. |
| `9c9c9d4`, December 21 | `9c9c9d4:patches/0003-runtime-session.patch:116`, `:138` | Same allowed names. |
| `63031fa`, December 24 | `P3:116`, `P3:138` | Same allowed names. P3 and P4 have no changes from `9c9c9d4`. |

Both historical full-provider revisions already pin Vibe `3.2.0` at their P2 line 38.
The existing filter fixture explicitly checks that `bash` disappears.
See `plugins/sub2api-mistral-provider/tests/test_mistral_acp_runtime_test.go:562`.

The inspected current and historical filters do not support the claim that a normal native bash schema reaches the remote provider.
A deployed version or captured egress request would be needed to show that exception.

#### A removed schema can still leave callable native routes and misleading history

Egress does not reconfigure Vibe's Core tool routes.
Core retains native direct routes from the filesystem settings.
See `V:harness/core/src/core/tools/resolved/assembly.rs:28`.
It resolves a returned model call by name through those routes.
See `V:harness/core/src/core/tools/resolved/mod.rs:129` and `V:harness/core/src/core/tools/execution/direct.rs:9`.

If the model emits a native `bash` call despite the filtered schema, Core can still resolve it.
The runtime then denies it because the Vibe allowlist excludes the native shell source.
See `V:vibe/app_server/_runtime.py:3477` and `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_local_actions.py:1800`.
The failed internal tool result can enter the next provider request.
See `V:harness/core/src/core/tools/execution/batch.rs:478` and `V:harness/core/src/core/turn.rs:858`.

Native programmatic routes also remain available to `run_typescript` and discovery.
This explains native-tool denial narratives without a caller OMP tool invocation.
It also explains why removing a top-level schema is insufficient to align the whole tool surface.

### 2. Configuration controls and a consistent tool surface

#### The incoming egress body contains normal Chat fields

Vibe's Mistral adapter constructs `model`, `messages`, and `temperature`.
It adds reasoning effort, sampling, token limits, and metadata when available.
With tools, it adds `tools` and `parallel_tool_calls=true`.
This code does not set `tool_choice`.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:172`.

Every tool has the normal nested shape:

```json
{"type":"function","function":{"name":"...","description":"...","parameters":{}}}
```

See the same file at `:741`.
Thus `function.name` is the correct filter selector.
If a `tool_choice` field is present, the current filter preserves it while some tools remain.
The filter removes it when it removes the complete tool surface.
See `P3:120`, `U:backend/internal/service/mistral_acp_egress.go:114`.

The generated generic prompt, caller instructions, and connector inventory normally occupy the system message.
Core's catalog placement defaults to the system prompt.
See `V:harness/core/src/core/features/catalogs.rs:27` and `V:harness/core/src/core/prompt/system.rs:60`.
The Mistral adapter sends system and user content with their roles.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:568`.
This path does not create a separate developer message for the plugin catalog.

Subsequent internal rounds also contain Vibe assistant calls and tool results.
The adapter serializes them at the same file's `:604` and `:612`.
Egress preserves those `messages` entries.

#### Available controls differ between Vibe config and Core settings

| Control | Effect in this ACP path | Source |
| --- | --- | --- |
| Config `enabled_tools` and `disabled_tools` | Filter Vibe-managed tools and runtime permission sources. They do not change the hardcoded filesystem Core setting. | `V:vibe/core/config/vibe_schema.py:1030`, `V:vibe/core/tools/manager.py:173`, `V:vibe/app_server/_runtime.py:2372` |
| Agent profile tool filters and `tools` permissions | Can narrow tools or set permission to `never`. They do not remove Core's hardcoded filesystem or programmatic settings. | `V:vibe/core/agents/models.py:97` and the same app-server settings. |
| Config or agent `system_prompt_id` | Selects the custom use-case prompt. Core still adds its generic tool guidance and connector inventory. | `V:vibe/app_server/_runtime.py:333`, `:2301`, `V:harness/core/src/core/prompt/system.rs:73` |
| ACP `session/new` extra options | This implementation discards `kwargs`. It accepts cwd, roots, and MCP servers, not arbitrary Core settings. | `V:vibe/acp/agent.py:671` |
| App-server SessionOptions | Supports ordinary tool filter overrides. No filesystem, sleep, or discovery feature override appears in this path. | `V:vibe/app_server/_runtime.py:3671` |
| Core `settings.tools.file_system.mode=disabled` | Removes native direct and programmatic filesystem tools. Vibe hardcodes the enabled value instead. | `V:harness/core/src/core/features/file_system/settings.rs:9`, `V:harness/core/src/core/tools/resolved/assembly.rs:84`, `V:harness/core/src/core/tools/resolved/program.rs:156` |
| Core `settings.tools.programmatic.sleep=disabled` | Removes `tools.self.sleep` and its group when no other self function exists. Vibe omits this field, so it stays enabled. | `V:harness/core/src/core/features/programmatic_tool_calling/settings.rs:28`, `V:harness/core/src/core/tools/resolved/program.rs:171` |
| Core `settings.tools.programmatic.mode=disabled` | Removes both discovery and `run_typescript`, plus the programmatic catalog. This would remove the caller bridge. | `V:harness/core/src/core/features/programmatic_tool_calling/settings.rs:24` |
| Core guidance `none` or custom guidance | Can change generic prose, but `none` still emits capability pointers. It does not remove programmatic tool-use guidance. | `V:harness/core/src/core/prompt/guidance.rs:16`, `:30`, `V:harness/core/src/core/prompt/system.rs:89` |
| Core program prompt templates | Can replace code-mode description, tool-use guidance, group inventory, and direct-only tool guidance. Vibe uses their defaults here. | `V:harness/core/src/core/features/programmatic_tool_calling/prompt.rs:9`, `V:vibe/app_server/_runtime.py:2328` |

No independent discovery-off setting exists in the inspected Core programmatic settings.
The public Vibe configuration schema has no binding for these lower-level feature settings.
The app server hardcodes `guidance="stock"`, enabled programmatic settings, sleep budget, and `file_system=FILE_SYSTEM`.
See `V:vibe/app_server/_runtime.py:2328`, `:2356`, and `:2372`.

Changing `guidance` alone is insufficient.
Even Core guidance `none` keeps the pointer to `search_tool_functions` while programmatic tools remain enabled.
The separate `programs.tool_use` text also tells the model to use `best_match`, `details`, then `run_typescript`.
See `V:harness/core/src/core/prompt/guidance.rs:12`, `:30`, and `V:harness/core/src/core/prompt/default_prompts.json:31`.

#### Removing search does not break the code-mode engine

`search_tool_functions` is a model-facing discovery operation, not a required runtime setup request.
Core registers callable program descriptors and discovery entries from the same complete accepted groups.
See `V:harness/core/src/core/tools/resolved/program.rs:54`.
`run_typescript` receives all program descriptors without a discovery prerequisite.
See `V:harness/core/src/core/tools/context.rs:98` and `V:harness/core/src/core/features/programmatic_tool_calling/execution.rs:199`.

The plugin already supplies every caller function's full schema in the inline catalog.
See `P3:520`, `U:backend/internal/service/mistral_acp_mcp.go:191`.
Therefore egress can remove the `search_tool_functions` schema while retaining `run_typescript` and caller MCP execution.
If a model still returns a search call, Core will handle it because Core remains programmatic-enabled.
See `V:harness/core/src/core/tools/execution/batch.rs:430`.

This change would not by itself remove native functions from the code-mode engine.
It also leaves search references in the system prompt and `run_typescript` description.
The current egress filter deliberately leaves `messages` byte-identical.
See `P3:113`, `U:backend/internal/service/mistral_acp_egress.go:107`.
Per user decision and `vibe-cli-native-prompt-controls.md`, Vibe's generated `messages[0]` stays unchanged on the local ACP path; alignment uses `tools[]` filtering (`run_typescript` only), native `<sub2api_tool_catalog>` wording, cold-history rewriting, streaming exact-name bridging, and correlated Round-2 tool-result warnings.

#### Cold history preserves old caller names and an alternative call grammar

The plugin joins incoming system and developer text into `turn.system`.
See `P4:476`, `U:backend/internal/service/mistral_acp.go:443`.
It renders the remaining cold history as one user text block.
See `P4:508`, `U:backend/internal/service/mistral_acp.go:475`.

For each historical assistant call, it inserts the original `message.ToolCalls` JSON:

```text
<conversation_history>
<message role="assistant">
...
<tool_calls>[{"function":{"name":"bash","arguments":"..."},"id":"...","type":"function"}]</tool_calls>
</message>
<message role="tool" tool_call_id="...">
...
</message>
</conversation_history>
```

This is an illustrative projection of the serialization, not a captured incident request.
The original function name and argument spelling remain unchanged.
See `P4:514`, `P4:526`, and `U:backend/internal/service/mistral_acp.go:481`, `:493`.
The outer tag escape protects wrapper syntax. It does not translate a caller name into an MCP-qualified invocation.

The active catalog instead uses:

```text
tools.mcp_sub2api_<hex>.<wire_name>(args): <description>
<full JSON schema>
```

It tells the model to call those functions through `run_typescript` and never use discovery.
See `P3:521`, `P3:536`, and `U:backend/internal/service/mistral_acp_mcp.go:192`, `:207`.
Thus cold history and the active catalog expose two different call forms.
The source directly explains the history imitation described at `O:1795`.
The history should identify prior calls as records and map their names to the active catalog, without teaching literal XML calls.

### 3. A silent tool-argument stream can reach the 180-second idle limit

#### Comments and blank lines reset the timer

The raw Chat reader uses `gateway.stream_data_interval_timeout`.
Its default is 180 seconds at `U:backend/internal/config/config.go:2715`.
The reader creates a line pump when that value is positive.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:350` and `:426`.

The scanner retains ordinary SSE lines through a bounded `bufio.ScanLines` split.
See `U:backend/internal/service/openai_gateway_cc_pipeline.go:51` and `U:backend/internal/service/sse_transport_limits.go:124`.
Every delivered line calls `resetTimer`, without testing for `data:`.
See `U:backend/internal/service/openai_gateway_anthropic_native_pump.go:119`.

Therefore `: keepalive\n\n` resets this timer twice, once for its comment line and once for its blank line.
A partial line without a newline does not reset it before the scanner yields that line.
The timeout measures time since the last delivered complete line, not total request duration.
At expiry, queued lines take priority over the timeout.
See `U:backend/internal/service/openai_gateway_anthropic_native_pump.go:98`.

#### ACP has no periodic caller-facing output during pure argument generation

ACP writes synthetic SSE only for an emitted text, reasoning, or caller tool batch, and for successful final output.
Its writer has no ticker or periodic comment path.
See `P4:833`, `P4:857`, `P4:948`, and `U:backend/internal/service/mistral_acp.go:800`, `:824`, `:915`.
Configuring a shared downstream keepalive does not add a write to this synthetic pipe.

Vibe receives and accumulates upstream tool-call argument deltas.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/adapters/mistral.py:376`.
Its provisional emitter returns immediately when a delta contains neither text nor reasoning.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_completion.py:138`.
Thus upstream argument bytes alone do not produce provisional text/thought output.

The plugin also keeps only text-bearing ACP updates in its output queue.
Tool progress and usage can update metadata without writing a caller SSE line.
See `P3:1637`, `P3:1667`, and `U:backend/internal/service/mistral_acp_runtime.go:893`, `:923`.
Even a busy worker or active physical upstream connection can therefore leave the synthetic pipe silent.

The resulting path is:

```text
last caller-facing thought/text line
  -> provider generates only a long tool call, or an internal step stays silent
  -> Vibe emits no provisional text/thought update
  -> ACP emits no SSE comment or data line
  -> raw line pump reaches the configured idle interval
  -> raw Chat closes the ACP body and reports stream failure
```

The raw reader closes the body at `U:backend/internal/service/openai_gateway_chat_completions_raw.go:445`.
Closing the ACP body cancels its turn at `P4:751`, `U:backend/internal/service/mistral_acp.go:718`.
Without a terminal signal, raw Chat returns a typed stream error at its `:499` and `:519`.
The shared classifier maps this idle error to the generic interruption message.
See `U:backend/internal/service/openai_stream_read_error.go:85`.

#### The two long requests fit this mechanism but lack the last-line timestamp

The source report gives these total caller durations:

| Turn | Total duration | Tail | Source |
| --- | ---: | --- | --- |
| S147:233 | 193.243 seconds | `Apply now.` | `O:725`, `O:1442` |
| S147:702 | 184.571 seconds | Unfinished quotation | `O:726`, `O:1453` |

Assume an effective 180-second interval and negligible timing overhead.
The last delivered line would occur near 13.243 or 4.571 seconds after request start.
These values are arithmetic consequences of the idle hypothesis, not measured chunk timestamps.
Startup, forwarding, and final error delivery add timing offsets.
The complete-turn duration alone does not establish a 180-second silent interval.

The decisive server evidence is the raw Chat `data interval timeout` warning with its configured `interval`.
See `U:backend/internal/service/openai_gateway_chat_completions_raw.go:452`.
The truncated-stream warning then reports the underlying cause at `:504`.
The request would follow another branch if its effective timeout differed or recent complete lines had arrived.

A future heartbeat must pass through the pipe read by raw Chat to reset this timer.
It must use the same serialized writer as semantic output and stop when the turn ends.
A heartbeat also needs an independent bound for stuck internal work, because it keeps the idle timer alive.

### 4. Intermediate output and useful retries share the same step budget

#### The adapter does not know which text will become final

`agent_message_chunk` becomes `text`. `agent_thought_chunk` becomes `reasoning`.
The parsed update has no physical attempt ID, phase, or final-text flag.
See `P3:1611`, `P3:1637`, and `U:backend/internal/service/mistral_acp_runtime.go:867`, `:893`.
The adapter immediately writes those updates as `content` and `reasoning_content`.
See `P4:870`, `U:backend/internal/service/mistral_acp.go:837`.

Vibe itself labels this output provisional.
Its completion emitter publishes text and reasoning while the provider request still runs.
See `V:harness/runtimes/python/python/mistralai_vibe_local_harness/vibe/_completion.py:138`.
Later tool results can trigger more completions in the same Vibe turn.
See `V:harness/core/src/core/turn.rs:858`.

The plugin records first output before each synthetic delta write.
See `P4:840`, `U:backend/internal/service/mistral_acp.go:807`.
This gives low first-output latency.
The source shows immediate forwarding, but has no comment that proves a particular TTFT design rationale.
It cannot retract an earlier narration chunk when Vibe later retries or changes its plan.

| Output condition | Current behavior | Source |
| --- | --- | --- |
| Ordinary auto tool choice | Streams every text and reasoning update immediately. | `P4:864`, `P4:907`, `U:backend/internal/service/mistral_acp.go:831`, `:874` |
| Cold required or forced tool choice, before caller MCP call | Withholds text and reasoning, up to 8 MiB. | `P4:864`, `U:backend/internal/service/mistral_acp.go:831` |
| Caller MCP batch accepted | Emits complete caller calls and releases withheld output first. Ends this caller step while Vibe waits for results. | `P4:880`, `P4:898`, `P3:1848`, `U:backend/internal/service/mistral_acp.go:847`, `:865`, `U:backend/internal/service/mistral_acp_runtime.go:1104` |
| Resumed caller step | Sets `toolSeen=true`, so the previous required-tool condition no longer withholds output. | `P4:858`, `U:backend/internal/service/mistral_acp.go:825` |
| Internal native tool or discovery event | Does not become a caller function call. It can lead to more internal text or reasoning. | `P3:1667`, `U:backend/internal/service/mistral_acp_runtime.go:923` |

The source therefore explains alternating text and thoughts and exposed pre-tool narration.
The model can also end with a policy-refusal answer and a successful `stop`, as S187:434 describes.
The adapter maps an ordinary successful Vibe stop to caller `stop`.
See `O:680`, `P4:767`, and `U:backend/internal/service/mistral_acp.go:734`.
A useful task outcome and a successful protocol finish are separate conditions.

#### One legitimate retry does not automatically exhaust the cap

The cap is a fixed constant: three physical requests without caller tools, six with them.
The code does not distinguish a syntax retry, discovery, native denial, or useful model continuation.
See `P3:2374`, `U:backend/internal/service/mistral_acp_runtime.go:1630`.
The counter increments at egress admission, before provider transport.
See `P3:182`, `U:backend/internal/service/mistral_acp_egress.go:176`.
The inspected source and retained commit text do not state why the exact values are three and six.

For example, this step uses two admitted model requests:

```text
attempt 1 -> run_typescript with a syntax error -> failed internal tool result
attempt 2 -> corrected run_typescript -> caller MCP call -> caller handoff
```

Core returns a syntax error as a failed result rather than immediately failing the ACP transport.
See `V:harness/core/src/core/features/programmatic_tool_calling/code_mode/v8.rs:460`.
The next completion then consumes one more physical attempt.
The tool operation itself does not increment the physical-request counter.

Discovery can consume more requests before that sequence.
`best_match`, `details`, an invalid program, and a corrected program can use four model requests.
Additional native denials or provider retries can consume the remaining budget.
The seventh admission stores the attempt-limit error, cancels upstream, and returns local HTTP 403 to Vibe.
See `P3:2384`, `P3:182`, and `U:backend/internal/service/mistral_acp_runtime.go:1640`, `U:backend/internal/service/mistral_acp_egress.go:176`.

A new caller step creates a new attempt list, including a resumed step.
See `P3:1783`, `U:backend/internal/service/mistral_acp_runtime.go:1039`.
A valid caller MCP call normally hands control back before another internal completion.
The cap therefore measures internal work before the current caller handoff, not total conversation tool calls.

`S011:3674` describes both native-tool confusion and `Unterminated template`.
See `O:98` and `O:959`.
Its 58.696-second duration is compatible with a short multi-round failure, rather than the 180-second idle mechanism.
See `O:711`.
The actual failed-step attempt count remains necessary to select the cap branch.

#### Direct HTTP avoids this internal Vibe loop

`vibe_http` forwards normalized caller Chat history and caller tool schemas directly to the provider.
It does not create the ACP native filesystem catalog, code-mode retry loop, or ACP physical attempt cap.
The sender selects the ACP branch only for `vibe_acp`.
See `P4:1927`, `U:backend/internal/service/mistral_http.go:739`.
The direct payload path starts at `P4:1612`, `U:backend/internal/service/mistral_http.go:424`.

Direct HTTP still shares the raw Chat idle reader and generic read-error classification.
It can therefore fail through an ordinary provider stall or broken transport.
It also forwards provider tool-argument deltas through its response normalizer instead of the ACP provisional text-only channel.
See `P4:2179`, `U:backend/internal/service/mistral_http.go:991`.

The built-in OMP `mistral` label does not prove a Sub2API `vibe_http` account lane.
It is a client provider label with its own endpoint and settings.
The corpus comparison supports a tool-bridge difference, while a controlled lane comparison still needs effective server mode evidence.

### Decision for the coordinator

Prioritize the tool surface as a confirmed implementation defect.
Keep native execution denied while removing native tools and discovery conflicts from the model input.
Preserve the caller MCP schema, names, arguments, and result handoff.
Then address silent active work with a serialized heartbeat and a separate internal-work bound, or an explicitly scoped timeout policy.

Do not raise the attempt cap as the sole correction.
That would allow more tool-denial rounds while leaving conflicting instructions in place.
One useful syntax retry already fits within six requests when earlier rounds leave enough budget.

For the two long events, get the effective timeout and raw Chat idle warning.
For the shorter hidden-tool events, get `Mistral ACP turn failed`, its attempt count, and the underlying failure.
See `P4:919`, `U:backend/internal/service/mistral_acp.go:886`.
Its logged `request_id` is the physical upstream ID, not the synthetic caller UUID.
The previous report traces that difference at `mistral-plugin-deep-dive-correlation.md:217`.

### Related specifications and validation scope

Relevant contracts are `.trellis/spec/plugins/mistral-provider.md:1`, `.trellis/spec/plugins/persistence-and-runtime.md:1`, and `.trellis/spec/engineering/errors-and-logging.md:1`.
They cover protocol isolation, runtime boundaries, stream termination, and useful error causes.
The existing filter fixture supports the bash-removal branch but does not execute real Vibe.
No build, test suite, runtime process, or model call ran during this round.
This report verifies source behavior and identifies the remaining incident evidence.
The temporary source checkouts were moved to system Trash. Their original directory no longer exists.

## Caveats / Not Found

- The remote deployment version, selected account mode, effective timeout, and internal event frames remain unavailable.
- Model narratives identify specific interfaces, but do not replace a captured provider request or internal tool result.
- The source does not contain a config-only switch for the full capability and prompt correction through this ACP path.
