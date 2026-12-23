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

Follow [Persistence and Runtime](persistence-and-runtime.md) for locked `mistral_usage_snapshot` and `mistral:*` rate-limit merges and idempotent SQL migrations.
Project Mistral fallback policy and quota snapshots into scheduler metadata so lane checks work before full account loads.
Verify Mistral changes through `python3 scripts/build.py` using the plugin's five flat test suites.

Wrong: match every `mistral-*` name before excluding Ollama Cloud tags, or leave `vibe-acp` processes running on shutdown.
Correct: reject colon-tagged names before Mistral fallback pricing, and stop the ACP runtime during gateway shutdown.
