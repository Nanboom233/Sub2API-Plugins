# Upstream Delta and Transport Analysis: codex-candy-eval v0.4.10 (`042c69b`)

- Task: `.trellis/tasks/12-26-codex-candy-eval-upstream-sync`.
- Upstream repository: `https://github.com/haowang02/cpa-plugin-codex-candy-eval` (public HTTPS, unauthenticated).
- Local submodule: `plugins/codex-candy-eval` at `0796c8a84af4d06c0615b13f66be6f10112e03fe` (clean `main`, no `upstream` remote).
- Sync target: upstream `refs/heads/main` == `refs/tags/v0.4.10` == `042c69b946d6a05345b3974617aac121426b3461` (2026-12-23 10:52 +0800). Delta from last synced commit `68e554740e11c373a9127ab5490f23f20bc28e0a` (second parent of `25a5d76`) is exactly one commit (`042c69b`). Orphan `refs/heads/badges` (`c01534e`) has no merge base with `main` and is excluded.
- Sub2API baseline: `UPSTREAM_TAG=v0.2.32` (`998890b`), matching latest public Sub2API release. Shared build kit (`scripts/build.py` `409094b6...`, `tests/support.py` `95a6843c...`) is byte-identical across parent, template, and plugin. All 7 patches pass `git apply --binary --check` on clean `v0.2.32`.

## 1. Commit `042c69b` Semantic Summary (19 files, `+477 / -190`)

- **Audio Eval (`internal/plugin/audio.go`, `audio_test.go`)**:
  - Synthesizes an 8 kHz 16-bit mono WAV clip of six 880 Hz beeps (`audioTones = "LSLLSL"`, 150 ms short, 600 ms long, 10 ms fade, 300 ms gaps/tail), base64-encoded once in `var audioClip`.
  - Prompt `audioPrompt`: asks model not to use external tools, output only the `L`/`S` sequence, or output `NO_AUDIO` if no audio arrived.
  - Sends one non-retried `codexTurn` (`user.text` + `user.audio`) under 3-minute `challengeTimeout`.
  - Classifies `err != nil && strings.Contains(err.Error(), "Audio input is not supported by this model")` -> `unsupported`; other error -> `failed` (500-rune truncate); non-empty `L`/`S`-only trimmed answer -> `heard`; else -> `unheard`.
  - In our Sub2API port, `Cancel` / `StopEvaluation` can cancel `auth.ctx`, so `evaluateAudio` checks `auth.ctx.Err() != nil` first -> `cancelled` (`"检测已取消"`), matching `siwc.go:58-62`.
- **Codex Responses-Lite wire refresh (`internal/plugin/codex.go`, `codex_test.go`, `data/codex_context.json`)**:
  - Upgrades UA from `codex-tui/0.163.0` to `codex-tui/0.180.0`.
  - Replaces deterministic UUIDv5 (`codexPrefix`, `uuidOID`, `uuidV5`, `crypto/sha1`) with UUIDv7 IDs (`"at_"+uuidV7()`, `"msg_"+uuidV7()`).
  - Replaces `codexText` with `codexPart{Kind, Provenance, codexContent}` and emits per-part `content_item_metadata` (`provenance`: `harness`, `developer_instructions`, `user`) with required `turn_id` and `create_time`.
  - Moves base instructions into `data/codex_context.json` `messages[0]` (`model.base_instructions`, 18,557 chars), shrinks `codex_context.json` from `70,018 B` (367 lines) to `58,735 B` (369 lines, SHA-256 `7e2b1ecda816f91e607406ea7d4136c50c5116988ec9736651623be6cc4d7db8`), adds `tools.deferred_namespaces`, and injects developer instructions into `messages[1]`.
  - Adds `reasoning.summary = "auto"`, `stream_options = {"reasoning_summary_delivery":"sequential_cutoff"}`, `client_metadata.originator = "codex-tui"`, `turn_metadata.workspace_kind = "projectless"`, `X-Codex-Exclude: tools,usage.attribution`, and `X-Codex-Exclude-Stream-Fields: delta.sequence_number,reasoning.added.encrypted_content`.
  - Drops `TestCodexPrefixMatchesCapturedThread` (retired deterministic IDs) and updates remaining wire tests to variadic `codexTurn`.
- **Timeout helper (`internal/plugin/model.go`)**: Upstream extracts `withAnswerLimit`; our port already owns identical `withModelTimeout` (`model.go:43-45`, used at `model.go:60` and `siwc.go:51`) and reuses it directly.
- **History schema 3 -> 4 (`internal/plugin/migration.go`, `state.go`, `state_test.go`)**: Bumps `historySchemaVersion` to `4`, adds `audios` history map, writes `history.v3.json` (`0600`) backup on first load, preserves existing four histories, adds `"audio"` clear scope, and rejects `schema_version > 4`.
- **UI & Version (`plugin.go`, `ui.go`, `web/*`, `scripts/test-ui.cjs`, `README.md`)**: Bumps `pluginVersion` to `"0.4.10"`, adds `音频` tab + `#audio-panel` + `web/audio.js`, updates tests and README. Zero license or dependency changes.

## 2. Official OpenAI Responses API and Model Evidence

Verified against OpenAI official documentation (`developers.openai.com/api/docs/guides/audio-understanding`, `developers.openai.com/api/reference/resources/responses/methods/create.md`, `developers.openai.com/api/docs/models/gpt-6.3-astra`):

- `POST /v1/responses` accepts inline audio as a flat content part `{"type":"input_audio","audio_url":"data:audio/wav;base64,<base64>"}` (WAV container omits `format`; raw PCM requires `format`). Nested `{"type":"input_audio","input_audio":{"data","format"}}` is Chat Completions only.
- `gpt-6.3-astra` is the only GPT model currently supporting native `input_audio` understanding on `/v1/responses`. `gpt-6.1-sol` and `gpt-6.2-sol` reject `input_audio`.
- `gpt-6.3-astra` is already present in Sub2API `internal/pkg/openai/constants.go:28` (`openai.DefaultModels` index 6).
- Result for our port: all four OpenAI Responses paths share one unified `audio_url` wire encoding, eliminating any need for a provider field on `codexeval.credential` or unused `inputAudio` struct in `codex.go`.

## 3. Sub2API `SendCodexEvaluation` 8-Path Transport Audit (`0004-admin-channel.patch`)

| # | Path | Trigger | `0.180.0` turn impact | Audio part behavior |
| --- | --- | --- | --- | --- |
| 1 | OpenAI OAuth default (`chatgpt.com`) | `isOAuth` (`:445`), default base | All body fields pass; native `enforceCodexIdentityHeadersWithUA` (`:584`) owns `User-Agent`/`Originator`/`version` | `audio_url` passes verbatim |
| 2 | OpenAI OAuth custom `base_url` | `isOAuth` + custom base (`:456-462`) | Same as #1 | `audio_url` passes verbatim |
| 3 | OpenAI API Key official (`/v1/responses`) | `officialAPIKey` (`:517`) | Body passes; `normalizeDeepSeekResponsesRequestBody` (`:523-528`) early-returns bytes unchanged for OpenAI | `audio_url` passes verbatim |
| 4 | OpenAI API Key / Upstream non-official Responses | `!chat` (`:486`), non-official base | Body + Codex allowlist headers (`:554`) pass | `audio_url` passes verbatim |
| 5 | Chat Completions route | `chat == true` (`:479-488`) | Source-compatible for text tests (Stage 2 test verification) | **Blocked by Guard B (`:488-489`)** — `apicompat` `chatcompletions_responses_bridge.go:1063-1112` has no `input_audio` |
| 6 | Anthropic (or Anthropic-routed non-OpenAI provider) | `:429-431` | `additional_tools` stripped (`:644-668`); source-compatible for text tests | **Blocked by Guard A (`:427-429`)** — OpenAI has no provider profile (`provider_profile.go:93,251,280,289`), so `:429` is unreachable once `Platform == PlatformOpenAI` |
| 7 | Antigravity API Key non-`gemini-` | `:432-434` | Same as #6 | **Blocked by Guard A (`:427-429`)** |
| 8 | Gemini / Antigravity | `:435-438` | Converts via Anthropic -> Gemini; source-compatible for text tests | **Blocked by Guard A (`:427-429`)** |

- **Header allowlist gap (`0004:554`)**: Currently copies 9 Codex headers and omits `X-Codex-Exclude` and `X-Codex-Exclude-Stream-Fields`. Both must be added and asserted in `test_service_account_codex_eval_service_test.go`.
- **Platform constant & shadow resolution (`0004:12,210,422-438`)**: Package `service` uses unqualified `PlatformOpenAI`. Platform dispatch uses shadow-resolved `credentialAccount` (after `:427`), and native `provider_profile.go:93,251,280,289` registers no multi-protocol profile for OpenAI, so Guard A (`credentialAccount.Platform != PlatformOpenAI` after `:427`) plus Guard B (`hasAudio && chat` after `:488`) cover 100% of non-OpenAI and converted paths with zero unreachable guards.
- **Error & retry semantics (`0001` `model.go:39-175`)**: `executeResponse` leaves HTTP 400 and plain sender errors unwrapped (non-retryable). `executeModel` returns transport errors before registering its `retryableError` defer. Calling `executeModel` directly guarantees one `Sender` call, zero retries, and preserves upstream `"Audio input is not supported by this model"` inside `"API returned 400: ..."`.
- **SIWC invariant (`0004:440`)**: Detection checks `strings.HasPrefix(headers.Get("User-Agent"), "cpa-siwc-check/")`; `pluginVersion` bump to `0.4.10` preserves this prefix and updates 4 test assertions (`runtime_test.go:595`, `service_test.go:345,382,728`).
- **`/api/v1/admin/accounts?lite=1` DTO (`account_handler.go:645`, `dto/types.go:343-434`)**: Exposes `platform`, `type`, non-sensitive `credentials`, and `extra`, while derived server routing remains backend-owned in `SendCodexEvaluation`.

## 4. Two-Parent Merge History Pattern

All prior upstream syncs (`c2a93f8`, `97bdc25`, `bae76a3`, `6fc5b1f`, `25a5d76`) keep only the Sub2API tree (`.github`, `.gitignore`, `LICENSE`, `README.md`, `assets`, `licenses`, `patches`, `scripts`, `tests`) while recording the upstream commit as parent 2 (`git rev-list --parents -n 1 HEAD` -> `<merge> <first-parent> <upstream-commit>`). Retired CPA files (`cmd/`, `internal/`, `go.mod`, `docs/`, `install.*`, etc.) never enter the submodule. Stage 3 records `0796c8a` + `042c69b` after explicit approval, with no submodule tag.
