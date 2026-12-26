# PRD: Sync codex-candy-eval Upstream v0.4.10

## Goal

Sync `haowang02/cpa-plugin-codex-candy-eval` from last synced commit `68e554740e11c373a9127ab5490f23f20bc28e0a` to `v0.4.10` (`042c69b946d6a05345b3974617aac121426b3461`, equal to upstream `main`) into `plugins/codex-candy-eval` on Sub2API `v0.2.32` (`998890b`).
Add the manual Audio Eval (`音频检测`) test scoped to OpenAI Responses API accounts, upgrade the Codex Responses-Lite turn wire format from `codex-tui 0.163.0` to `0.180.0` with the refreshed `codex_context.json`, bump `history.json` from schema 3 to 4 with `history.v3.json` backup, update version strings and documentation to `v0.4.10`, and record a verified two-parent merge commit in Stage 3 after explicit approval.

## Confirmed Facts

Primary-source evidence is recorded in `research/upstream-v0410-analysis.md` and `research/patch-census-and-preview.md`.

- **Repository baseline**: Parent `HEAD` is `8187201` with zero tracked changes. Submodule `plugins/codex-candy-eval` is clean on `main` at `0796c8a`. Shared build scripts (`scripts/build.py`, `tests/support.py`) are byte-identical across parent, template, and plugin. Active `UPSTREAM_TAG` is `v0.2.32` (`998890b`), matching the latest Sub2API release. All 7 existing patches pass `git apply --binary --check` on a clean `v0.2.32` tree.
- **Upstream delta (`68e5547..042c69b`)**: Single commit `042c69b` (`v0.4.10` == upstream `main`, orphan `badges` branch excluded). It adds `audio.go` (`880 Hz` 8 kHz 16-bit mono WAV `LSLLSL` stimulus, single non-retried 3-minute request, statuses `heard` / `unheard` / `unsupported` / `failed`), rewrites `codex.go` to `codex-tui 0.180.0` (UUIDv7 IDs, per-part `provenance`, `X-Codex-Exclude` and `X-Codex-Exclude-Stream-Fields` headers, `stream_options`, `reasoning.summary: "auto"`, `client_metadata.originator`, `workspace_kind: "projectless"`, `messages[0]` base instructions), refreshes `data/codex_context.json` (`70,018 B` / 367 lines -> `58,735 B` / 369 lines, SHA-256 `7e2b1ecda816f91e607406ea7d4136c50c5116988ec9736651623be6cc4d7db8`), bumps history schema 3 -> 4, adds the Audio UI tab and `web/audio.js`, bumps `pluginVersion` to `"0.4.10"`, and makes zero license or dependency changes.
- **Transport and model verification**:
  - Official OpenAI documentation (`developers.openai.com/api/docs/guides/audio-understanding`, `developers.openai.com/api/reference/resources/responses/methods/create.md`, `developers.openai.com/api/docs/models/gpt-6.3-astra`) confirms that `gpt-6.3-astra` is the only GPT model accepting `input_audio` on `/v1/responses` and that official `/v1/responses` uses the same flat `{"type":"input_audio","audio_url":"data:audio/wav;base64,..."}` content part as ChatGPT Codex.
  - Source analysis of `codex-tui 0.180.0` fields shows compatibility with existing `candy`, `fingerprint`, `pelican`, and `siwc` paths (full test confirmation runs in Stage 2). `patches/0004-admin-channel.patch:554` currently omits `X-Codex-Exclude` and `X-Codex-Exclude-Stream-Fields`.
  - Sub2API `apicompat` lacks `input_audio` fields (`apicompat/types.go:446-461`) and silently drops unknown parts on Chat Completions, Anthropic, Antigravity, and Gemini conversions, which would misreport `NO_AUDIO` as `unheard`. `normalizeDeepSeekResponsesRequestBody` (`0004:523-528`) returns OpenAI account bodies untouched.
  - Native OAuth identity enforcement (`openai_codex_identity.go:225-239`) overrides `User-Agent`, `Originator`, and `version` on OAuth paths by default. SIWC detection depends on the `cpa-siwc-check/` UA prefix (`0004:440`) and preserves that prefix at `0.4.10`.
  - `gpt-6.3-astra` already exists in `openai.DefaultModels` (`constants.go:28`).

## Requirements

1. **Core package and state (`patches/0001-evaluation-core.patch`)**:
   - Upgrade `backend/internal/codexeval/codex.go` to the `codex-tui 0.180.0` wire shape: replace `codexText`/`codexPrefix`/`uuidOID`/`uuidV5` (and `crypto/sha1`) with UUIDv7 IDs, `codexPart`, `textPart`, `codexPartMetadata`, per-part `provenance`, `codexContent.AudioURL` (omitting unused `inputAudio`), `codexReasoning.Summary = "auto"`, `codexRequest.StreamOptions`, `codexClientMetadata.Originator = "codex-tui"`, `codexTurnMetadata.WorkspaceKind = "projectless"`, `X-Codex-Exclude`, `X-Codex-Exclude-Stream-Fields`, and `messages[0]` base instructions.
   - Add `backend/internal/codexeval/audio.go` implementing the `LSLLSL` WAV generator, single non-retried `executeModel` call with `"sub2api-account:"+auth.ID` and `withModelTimeout(auth.ctx, challengeTimeout)` (reusing existing `withModelTimeout`), parent-context cancellation (`cancelled` with `"检测已取消"`), and `unsupported` (with empty `Error`, matching upstream) / `failed` / `heard` / `unheard` classification using `audioRecord` embedding `recordMeta` (reading `res.Answer`).
   - Update `model.go` (`askCodex` passes `textPart("user.text", userProvenance, prompt)`), `runtime.go` (add `audioResults`, allow effort-suffixed models in `validModelName` for `audio`, add `case "audio"` in `start()` type switch and dispatch leaving `r.Progress = nil` like `pelican`/`siwc` without adding a write-only running map or custom progress struct, expose `"audio"` in `State()`), and `state.go` (`historySchemaVersion = 4`, `persistedState.Audios` `json:"audios,omitempty"`, schema 3 -> 4 migration with `history.v3.json` backup, `"audio"` clear scope, and `"all"` reset/rollback).
2. **Embedded context data (`patches/0002-evaluation-data.patch`)**:
   - Replace `backend/internal/codexeval/data/codex_context.json` verbatim with upstream `042c69b` (`58,735 B`, 369 lines, SHA-256 `7e2b1ecda816f91e607406ea7d4136c50c5116988ec9736651623be6cc4d7db8`), leaving `shared_detector.bin` and `data/lm-detector/*` byte-identical.
3. **Admin transport adapter (`patches/0004-admin-channel.patch`)**:
   - Add `"X-Codex-Exclude"` and `"X-Codex-Exclude-Stream-Fields"` to the Codex header allowlist (`0004:554`).
   - Add JSON content-part inspection `responsesBodyHasAudioInput`, one shared `errAudioOnlyOpenAIResponses`, and two fail-closed guards in `SendCodexEvaluation` rejecting requests carrying `input_audio` when `credentialAccount.Platform != PlatformOpenAI` (covering all non-OpenAI platforms including Anthropic, Antigravity, and Gemini; OpenAI has no multi-protocol provider profile in Sub2API `v0.2.32`) or when `chat == true` (Chat Completions), returning `errAudioOnlyOpenAIResponses` before any conversion or upstream call.
4. **Embedded UI and version (`patches/0006-evaluation-ui.patch`)**:
   - Bump `pluginVersion` to `"0.4.10"` and embed `web/audio.js` (`/*AUDIO_SCRIPT*/`) in `web.go`.
   - Add `web/audio.js`, `tab-audio` (`音频检测`) and `#audio-panel` (verbatim upstream intro sentence, `#siwc-panel`-style toolbar with `分组`, `模型`, `测试全部`, `@media (max-width: 768px)` full-width `#audio-toolbar > .btn`, 1-line `账户` legend, and upstream-aligned 5-column grid `["账户", "最近一次"]` + `meta: ""` in `style.css`), `AUDIO_STATUS` (`heard`, `unsupported`, `unheard`, `cancelled`, `failed`, `skipped`), and inline `historyCard` rendering.
   - Keep `DEFAULT_MODEL = "gpt-6.1-sol"` for existing four tabs (`candy`, `fingerprint`, `pelican`, `siwc`) and default only `audio-model` to `AUDIO_DEFAULT_MODEL = "gpt-6.3-astra"` with full catalog `ids`, registering `"audio-model"` in `initializeModelPickers` and persisting `PREF_STORE + ".audio"`.
   - Scope `audio-` in `web/credentials.js` (`matchesCredentialType` and `fillCredentialTypes`) to OpenAI platform (`accountPlatform(a) === "openai"`), insert `audio-`/`audioSelected` inline at existing sibling array sites across `web/credentials.js`, `web/catalog.js`, `web/app.js`, and `web/inspection.js` matching upstream diff shape, wire `audios`, `audio_running`, `BUSY_TESTS`, cross-group busy label, clear scope, and run action, and preserve the footer link order (`CPA MIT`, then `LGPL-3.0`, then `版本 v0.4.10`).
5. **Tests and documentation**:
   - Update `test_codexeval_codex_test.go`, `test_codexeval_fingerprint_test.go` (`TestFingerprintModelMatch` schema 3 -> 4 unchanged-file assertion), `test_codexeval_runtime_test.go`, `test_service_account_codex_eval_service_test.go`, `test_ui.cjs`, and add flat `test_codexeval_audio_test.go`.
   - Update `plugins/codex-candy-eval/README.md` (audio table/section, OpenAI Responses scope note, 1.1 万 Token / no-retry / timeout / stoppable text, `history.v3.json` rollback entry) and parent `README.md:10` (add `音频` to plugin description) after explicit user approval of this plan.
6. **Stage 3 two-parent merge (after Gate 2 and explicit approval)**:
   - Fetch public upstream `042c69b946d6a05345b3974617aac121426b3461` without user Git credentials, record a signed two-parent merge commit (`0796c8a` + `042c69b`) keeping retired CPA files absent, verify `git rev-list --parents -n 1 HEAD`, and update the parent submodule pointer after explicit approval.

## Out of Scope and Accepted Limits

- Extending automatic inspection (`0005-inspection.patch`), `accounts.extra` namespaces, or `settings` table keys to audio evaluation.
- Supporting audio evaluation on non-OpenAI platforms or Chat Completions / Anthropic / Antigravity / Gemini converted paths.
- Changing the default model (`gpt-6.1-sol`) on `candy`, `fingerprint`, `pelican`, or `siwc`.
- Touching `0003-vendor-assets.patch`, `0005-inspection.patch`, `0007-sub2api-integration.patch`, `scripts/build.py`, `tests/support.py`, `LICENSE`, `licenses/*`, `.github/workflows/build.yml`, `.trellis/spec/*`, or any sibling plugin.
- Creating a submodule release tag or merging upstream's orphan `badges` branch.
- Live third-party OpenAI API calls and executing non-Darwin binaries locally (all five targets compile and pass static format/timestamp checks; Darwin `arm64` runs live setup-mode smoke).

## Acceptance Criteria

- [ ] Only the 11 approved files inside `plugins/codex-candy-eval` plus parent `README.md` (12 files total) are modified. Zero retired CPA files enter the tree.
- [ ] All 7 standalone Candy patches and combined plugin patches pass `git apply --binary --check` on clean Sub2API `v0.2.32`, with clean `gofmt -l` and zero whitespace errors on modified hunks.
- [ ] `env -u CC UPSTREAM_TAG=v0.2.32 PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py` exits `0`, passing all updated Codex wire tests, new audio classification/wire/cancellation tests, schema 3 -> 4 migration and `history.v3.json` tests, adapter header-allowlist and OpenAI-Responses guard tests, `test_ui.cjs`, sibling plugin suites, installer tests, and producing 10 fresh binaries across 5 platforms newer than every modified source.
- [ ] Built-host Chromium (`1440x900 2x` light, dark, empty, and footer views plus `768x900` responsive toolbar check of `/codex-eval` inside `/admin/codex-eval`) verifies the 6-tab bar (`糖果 / 指纹 / 音频检测 / 鹈鹕 / SIWC / 设置`), verbatim upstream intro, `audio-model` defaulting to `gpt-6.3-astra` while sibling tabs stay `gpt-6.1-sol`, OpenAI-only account filtering with type dropdown, all 6 audio statuses (`heard`/`unsupported`/`unheard`/`cancelled`/`failed`/`skipped`) plus running state, full-width mobile `#audio-toolbar > .btn`, keyboard navigation, ARIA attributes, footer link order + `v0.4.10`, zero horizontal overflow, zero console/page errors, and zero leaked internal scaffolding.
- [ ] Compiled Darwin `arm64` binary passes `-version` (`0.2.32`), `-help`, isolated setup-mode HTTP `200` (`/health` and `/setup/status`), `SIGTERM` teardown, and schema 3 -> 4 `history.v3.json` migration reload verification.
- [ ] Stage 3 (after explicit approval) records a verified signed two-parent merge (`0796c8a` + `042c69b`) in `plugins/codex-candy-eval`, updates parent `README.md` and submodule pointer, and passes fresh Gate 3 audit.
