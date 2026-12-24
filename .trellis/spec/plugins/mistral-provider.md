# Mistral Provider

Owner: `plugins/sub2api-mistral-provider/patches/` and five flat test suites under `plugins/sub2api-mistral-provider/tests/`.

## Isolate platform catalog and protocols

Keep every Mistral registration, route, and protocol change strictly scoped to platform `mistral`.
Keep Mistral pricing and admin UI edits isolated from unrelated platforms too.
Return Mistral default models for unmapped Mistral accounts before other platform-specific branches in admin model discovery.
Expose Mistral default models in gateway and Composite discovery without leaking static defaults to CN multi-protocol providers.
Reuse upstream shared model filters rather than bypassing channel policies when serving Mistral model lists.
Reject the Anthropic API protocol for Mistral accounts so they stay on supported transport paths.

## Guard fallback pricing order

Evaluate Mistral fallback pricing before the Ollama Cloud `mistral-large-3` branch so official Mistral models resolve to Mistral prices.
Keep colon-tagged Ollama Cloud model names excluded from Mistral matching so Ollama Cloud pricing remains intact.
Register Mistral identified token pricing alongside fallback pricing checks.

## Manage ACP runtime, quota, and migrations

Stop the `vibe-acp` runtime manager cleanly during gateway shutdown so child processes never outlive the server.
Stage managed ACP downloads and private GLIBC files in temporary directories and promote them atomically after smoke checks pass.
Split child process control by host OS and clean up pipes and processes on cancellation or error.
Keep Vibe-generated `messages[0]` byte-identical in ACP egress; constrain tool routing only through the Vibe-native `system_prompt_id` catalog, egress `tools[]` filtering (`run_typescript` only when caller tools exist), exact-name streaming bridging finalized solely on `data: [DONE]` after raw `observeACPChunk` accounting, and correlated trailing `role: "tool"` corrective notes.
Derive cold-history and MCP catalog routes from the same `acpToolGroup` and `acpMaxMCPToolName - len(group) - 1` limit (`sess.mcpAlias` strips `mcp_` and retains `sub2api_`), avoiding duplicate prefixes or truncated-name mismatches.
Reuse `Gateway.StreamDataIntervalTimeout` (`anthropicNativeStreamInterval`) and `Gateway.StreamKeepaliveInterval` for ACP setup, body-read, and active-turn idle bounds plus serialized post-output `: keepalive` comments; never refresh real activity from keepalives, publish concrete causes before `cancelEmit`, and report Windows child exit codes via `ExitCode() int` matching Unix `*exec.ExitError`.
Enforce `tool_choice` (`required` or forced) per request even on resumed ACP steps, and fail active-caller turns on unsolicited `stopReason: "cancelled"` before frozen-batch emission.

Follow [Persistence and Runtime](persistence-and-runtime.md) for locked `mistral_usage_snapshot` and `mistral:*` rate-limit merges and idempotent SQL migrations.
Project Mistral fallback policy and quota snapshots into scheduler metadata so lane checks work before full account loads.
Verify Mistral changes through `python3 scripts/build.py` using the plugin's five flat test suites.

Wrong: match every `mistral-*` name before excluding Ollama Cloud tags, or leave `vibe-acp` processes running on shutdown.
Correct: reject colon-tagged names before Mistral fallback pricing, and stop the ACP runtime during gateway shutdown.
