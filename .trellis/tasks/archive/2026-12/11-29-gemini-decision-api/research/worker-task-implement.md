# Worker task 3: IMPLEMENT Gemini Decisions API plugin (`plugins/gemini-decisions`)

Callback terminal: t1t1. Only you run `hc send t1t1`; your subagents must never run `hc send`.
Active task: .trellis/tasks/11-29-gemini-decision-api (status in_progress, approved by user after spec audit).

Read first: `prd.md`, `design.md`, `implement.md`, and EVERY file listed in `implement.jsonl` (including
`error-handling.md`, `logging-guidelines.md`, `code-reuse-thinking-guide.md`, `cross-layer-thinking-guide.md`).
Follow `implement.md` sections 1–4. You own code, tests, `.gitmodules`, submodule scaffolding, and builds.

## In scope for you

1. **Scaffold `plugins/gemini-decisions` (`implement.md` section 1)**:
   - Copy aligned build-kit files from `plugins/sub2api-plugin-template`: `.github/workflows/build.yml`,
     `.gitignore`, `LICENSE`, `licenses/`, `scripts/`, and `tests/{support.py,test_build.py,test_installer_test.go}`.
   - Do NOT copy `README.md`. Do NOT add nested `.trellis/`, root `go.mod`, or `THIRD_PARTY_NOTICES.txt`.
   - Run `git init -b main` inside `plugins/gemini-decisions`, set `origin` to
     `https://github.com/Nanboom233/sub2api-gemini-decisions` (do NOT commit, do NOT push, do NOT touch GitHub).
   - Register `[submodule "plugins/gemini-decisions"]` in root `.gitmodules` (`path = plugins/gemini-decisions`,
     `url = https://github.com/Nanboom233/sub2api-gemini-decisions`).
   - Verify all 13 shared build-kit files match SHA-256 across root and all 5 submodules.

2. **Implement & export `plugins/gemini-decisions/patches/gemini-decisions.patch` (`implement.md` section 2)**:
   - Work in a pristine temporary `v0.2.26` (`9494105c7e350937a61bd78b3f913a5a10867f58`) tree in `/tmp` using
     unauthenticated Git (`git -c credential.helper=`).
   - Implement ONLY the 3 new upstream Go files (`backend/internal/pkg/geminidecisions/decisions.go`,
     `backend/internal/service/gemini_decisions_service.go`, `backend/internal/handler/gemini_decisions_handler.go`)
     and the 5 minimal seams (`routes/gateway.go`, `handler/endpoint.go`, `service/billing_service.go`,
     `service/content_moderation_input.go`, `securityaudit/prompt_snapshot.go`).
   - Verify `requestmodel.FromBodyForRoute` vs `FromBodyCandidates` (`requestmodel.go:86-108`) before editing
     `compositeGeminiTarget` so body-model extraction + body restoration works cleanly on `POST /v1beta/decisions`.
   - Zero edits to `gemini_messages_compat_service.go`, `gemini_v1beta_handler.go`, `wire.go`, `wire_gen.go`,
     `admin.go`, `admin_account.go`, or `frontend/`.
   - Strict contract rules:
     - Close `resp.Body` immediately on every attempt before retry wait or return.
     - Check cancellation with `errors.Is`; use context-aware timer wait during backoff (never blocking `time.Sleep`).
     - Never write to `c.Writer` when returning `UpstreamFailoverError`.
     - Never replay or fail over after an accepted 2xx response (record `response_error` ops event on unreadable/oversized 2xx).
     - Never log `x-goog-api-key`, request/response bodies, or prompt text.
     - Zero test files inside `patches/gemini-decisions.patch`.
   - Verify standalone `git apply --binary --check` + `git diff --check`, AND combined lexical application
     (`codex-candy-eval` -> `gemini-decisions` -> `gemini-signature-rectifier` -> `sub2api-quota-extension`)
     with zero rejected hunks and zero file overlap with existing plugins.

3. **Add flat native Go tests (`implement.md` section 3)**:
   - Under `plugins/gemini-decisions/tests/` (flat, `// sub2api-package:` headers, synthetic credentials only):
     `test_gemini_decisions_protocol_test.go`, `test_gemini_decisions_service_test.go`,
     `test_gemini_decisions_handler_test.go`, `test_gemini_decisions_routes_test.go`,
     `test_gemini_decisions_prompt_audit_test.go` (combine cleanly if fewer files are more cohesive, while
     matching each target package's `// sub2api-package:` header cleanly!).
   - Run `gofmt -d`, `go test -tags=unit` AND `go vet -tags=unit` across ALL affected packages
     (`./internal/pkg/geminidecisions`, `./internal/service`, `./internal/handler`, `./internal/server/routes`,
     `./internal/securityaudit`) in the temporary tree because `scripts/build.py` only vets `./internal/server`,
     `./internal/server/routes`, and `./internal/web`!

4. **Build gates (`implement.md` section 4)**:
   - Standalone build in `plugins/gemini-decisions`: `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` (exit 0, 10 binaries, darwin-arm64 `-version` = `0.2.26`).
   - Argument-free combined build in root: `python3 -B scripts/build.py` (exit 0, auto-selects `v0.2.26`, all 4 active plugins + common suites pass, 10 binaries in `dist/build/`, darwin-arm64 `-version` = `0.2.26`).

## NOT yours (chief handles)

- Do NOT edit `.trellis/spec/**` or root `README.md`.
- Do NOT create a remote GitHub repo, commit, push, or use `gh`/GitHub credentials.
- Leave `.vscode/` untouched.

## Anti-bloat rules (chief will reject otherwise)

- No 200-line Decisions schema validator, no full `answers` structs, no fake `ListModels`/`GetModel` entries,
  no version checks/shims, no unused constants/env vars, no exported internal types, no pass-through wrappers,
  no single-call helpers, no redundant params, no crowded multi-statement lines, no braceless `if`/`for`.
- Keep comments in English matching upstream codebase conventions.

## Safety & cleanup

- Temp trees outside repo (`/tmp`), clean up all temp trees to Trash after finishing (do NOT leave stray logs
  in `/tmp` unless strictly needed; put all metrics directly in the report). Kill only process groups/PIDs you
  started. `python3 -B`, zero Python caches in repo.

## Report

Write `.trellis/tasks/11-29-gemini-decision-api/research/implementation-report.md` containing:
- Exact patch stats (files, hunks, +/- lines, zero overlap proof with other 3 plugins)
- `FromBodyForRoute` vs `FromBodyCandidates` verification result
- Complete test inventory (file, `// sub2api-package:`, test names, pass counts, `go vet -tags=unit` results on all 5 packages, `gofmt -d` check)
- 13-file build-kit SHA-256 verification across all 6 repositories
- Standalone and combined build exit codes, auto-selected tag/commit, 10+10 binary list with mtimes vs latest source edit mtime, Darwin `arm64` `-version` output
- `git status` of root and `plugins/gemini-decisions` and cleanup proof

Then `hc send t1t1` a 3-line summary with the report path.
