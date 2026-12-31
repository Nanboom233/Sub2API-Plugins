# Implementation Plan: Sub2API v0.2.34 Upgrade

> Execute steps below only after explicit Stage 2 user approval and `task.py start`. Follow frozen `design.md` `R1`-`R7` and `research/v0234-plan-evidence.md`. Run Go builds and tests exclusively through `python3 -B scripts/build.py`. Move temporary scratch paths to `/usr/bin/trash`. Do not create temporary git commits or run `git commit` / `git push` before Stage 3 per-commit user approval. Reuse existing Go caches instead of creating a duplicate `/tmp` `GOCACHE`.

## Step 1 — Non-Commit Standalone-First Patch Adaptation (`R1`, `R2`)

1. Create a fresh detached `/tmp` worktree of clean Sub2API `v0.2.34` (`73c6954c498473e98a166d2143d5653dae8458d3`) with zero sibling plugins applied.
2. Apply `plugins/gemini-decisions/patches/gemini-decisions.patch` via `git apply --binary`.
3. Update `backend/internal/handler/gemini_decisions_handler.go:230` from `classifyNoAccountErrorFromGin(c, h.gatewayService, apiKey, effectiveModel, requestedBillingModel, service.PlatformGemini)` to `classifyNoAccountSelectionErrorFromGin(c, h.gatewayService, apiKey, effectiveModel, requestedBillingModel, service.PlatformGemini, err)`, keeping `:231-236` (`classifySelectionFailureError(err, cls)`, `if !cls.ModelNotFound`, `h.decisionsError`) intact.
4. Run `gofmt -w backend/internal/handler/gemini_decisions_handler.go`, mark all `3` `new file mode` paths (`backend/internal/handler/gemini_decisions_handler.go`, `backend/internal/pkg/geminidecisions/decisions.go`, `backend/internal/service/gemini_decisions_service.go`) via `git add -N`, remove any scratch artifacts, emit `git diff --binary -U3` (LF) into `plugins/gemini-decisions/patches/gemini-decisions.patch`, and assert exact `11` `diff --git` section and `3` `new file mode` parity.
5. Verify sequential `git apply --check --binary` followed by `git apply --binary` on fresh `v0.2.34` worktrees for every standalone plugin stack and across all `16` patches in `scripts/build.py` order (`rc=0`, `fuzz=0`, empty `gofmt -l backend`, `git diff --check` `rc=0`), then move `/tmp` scratch trees to `/usr/bin/trash`.

## Step 2 — Gemini Decisions Black-Box Test Update (`R3`)

1. In `plugins/gemini-decisions/tests/test_gemini_decisions_handler_test.go:1110-1117`, collapse the `if tc.claim != nil` split inside `TestGeminiDecisionsSystemOneBridgeChannelRestrictionsFollowTheBilledModel` so every rejected model asserts `http.StatusNotFound` and `decisionsWireError(t, rec, "model_not_found")`, zero upstream calls, and zero usage records.
2. In the same file, add one black-box test exercising `POST /v1beta/decisions` (`serveDecisionsHandlerHTTP` + `decisionsRestrictedChannel`) asserting the Google error wire envelope written by `googleErrorWithType` (HTTP `404`, top-level `"type"` absent, `error.code == 404`, `error.status == "NOT_FOUND"`, non-empty `error.message`, matching existing assertions at `:1357-1365`), zero upstream calls, and zero usage records. Follow `.trellis/spec/engineering/testing.md` strictly (no source scans, no error-prose matching, no test-only production hooks).

## Step 3 — Workflow Pins and Gemini-Owned READMEs (`R1`, `R4`)

1. Update `.github/workflows/build.yml:11` (`default: v0.2.33` -> `default: v0.2.34`) identically across all `7` repositories. Verify `1` shared SHA-256 across all `7` copies and confirm baseline SHA-256 parity across all `12` unedited shared build-kit files and all `15` unmodified patches.
2. Using a Gemini agent only, update root `README.md` (`11` lines: `:24,26,30,31,32,33,34,41,42,48,126`) and `plugins/sub2api-plugin-template/README.md:17` (`1` line) from `v0.2.33` to `v0.2.34`, and confirm hidden-file `rg` across all `7` repositories finds zero active `v0.2.33`, `v0.2.32`, `v0.2.31`, or `v0.2.30` pins.
3. Run targeted verification of `plugins/gemini-decisions` via `UPSTREAM_TAG=v0.2.34 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 -B scripts/build.py` inside `plugins/gemini-decisions` (deferring the authoritative 5-platform combined build to the independent `Gate 2` checker in Step 4) and move any temporary `/tmp` paths to `/usr/bin/trash` before handing off to `Gate 2`.

## Step 4 — Independent Non-Implementer Build, Smoke Verification, and Gate 2 (`R5`, `R6`, `R7`)

1. Have the **independent non-implementer `Gate 2` checker** run the authoritative unfiltered `UPSTREAM_TAG=v0.2.34 python3 -B scripts/build.py` from the parent repository (`rc=0`, all `16` patches applied, all `37` plugin suites + `2` root common suites passing with any OS skips recorded, `10` fresh mode-`0755` executables published across `5` platforms newer than every modified source file).
2. Audit all `10` binaries (ELF/Mach-O/PE32+, mode `0755`, SHA-256 register), inspect both rendered Markdown READMEs (`Add-on A`), and execute Darwin `arm64` fresh-install setup-mode smoke (`Add-on B`) on an isolated `/tmp` runtime copy of `dist/build/darwin-arm64/sub2api-plugins-v0.2.34-darwin-arm64` (`-version` exit `0` containing `0.2.34` in `Sub2API 0.2.34 (...)`, `-help` exit `0`, `GET /setup/status` HTTP `200` without redirects with JSON `data.needs_setup=true`, `SIGTERM` exit `0` `< 10s`, zero child survivors), then move the `/tmp` smoke directory to `/usr/bin/trash`.
3. Confirm exact `11`-content-file diff scope across `7` repositories, zero staged/bundled `__pycache__` / `*.pyc` / `._*`, and close any modified-line `Gate 2` blockers (`0` blockers).

## Step 5 — Stage 3 Spec Review, Fresh Gate 3 Audit, and Sequential Commits (`R7`)

1. Walk through Phase 3.3 spec update review (asking the user first if any spec edit is proposed).
2. Run fresh zero-context full-scope `Gate 3` audit (`get_context.py --mode packages`), reusing the recorded independent `Gate 2` build and smoke evidence while code, inputs, and environment remain unchanged.
3. Follow `git-commit` for sequential user-approved commits (`6` submodules first, then the parent repository with its `2` edited files plus `6` updated submodule gitlinks), then present the Phase 3.5 wrap-up reminder before any archive or journal action.
