# Implementation Plan: Remove System One Model Allowlist, Simplify Bridge Plumbing, and Add gemini-decision-2 Fallback Pricing

Follow `prd.md` and `design.md` strictly. Edit only `plugins/gemini-decisions/patches/gemini-decisions.patch` and `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go`. Round 1 already applied the allowlist removal, `gemini-decision-2` fallback pricing, and initial test updates in the working tree. Apply this revision delta so the final working tree satisfies the full contract.

## Ordered Implementation Checklist

1. **Apply revision edits in an isolated `/tmp` `v0.2.32` checkout and regenerate patch**
   - Clone `https://github.com/Wei-Shaw/sub2api.git` (`--depth 1 --branch v0.2.32`) into `/tmp`, detach at `refs/tags/v0.2.32`, and apply the working-tree `plugins/gemini-decisions/patches/gemini-decisions.patch` via `git apply --index --binary` (preserves all 3 `new file mode 100644` files).
   - Edit `backend/internal/handler/gemini_decisions_handler.go`:
     - In `SystemOneDecisions`: delete `resolvedModel, _ := service.ResolvedUpstreamModelFromContext(...)` and call `geminidecisions.TranslateSystemOneRequest(body)`.
     - In `serveDecisions` doc comment: state billing uses `effectiveModel` and the inflight estimate passes pre-channel `req.baseModel`. Keep `tokenInflightEstimate(req.baseModel, req.wireBody)` unchanged.
     - In `serveDecisions`: pass `requestedBillingModel` instead of `req.clientModel` as `displayModel` to `classifyNoAccountErrorFromGin`.
     - Keep `GeminiV1BetaDecisions` `ResolvedUpstreamModelFromContext` override untouched.
   - Edit `backend/internal/pkg/geminidecisions/decisions.go`:
     - Change `TranslateSystemOneRequest` to `TranslateSystemOneRequest(body []byte)`, update its doc comment, delete `resolvedModel` trimming, and call `systemOneBaseModel(root["model"])`.
     - Change `systemOneBaseModel` to `systemOneBaseModel(raw json.RawMessage)` and remove the `resolvedModel` branch while keeping structural checks, `jev-*` guards, and `IsJevModel -> GeminiDecisionsModel` / `clientModel` fallback.
   - Keep `backend/internal/service/billing_service.go` exact `"gemini-decision-1"` and `"gemini-decision-2"` `$0.10 / 1M` fallback pricing unchanged.
   - Run `gofmt -w`, `git add -A`, and regenerate `plugins/gemini-decisions/patches/gemini-decisions.patch` via `git diff --cached -U3 --binary`.
   - Confirm all 11 `diff --git` sections remain with hunk-body changes (vs `HEAD`) confined to `gemini_decisions_handler.go`, `decisions.go`, and `billing_service.go`, verify `git apply --check --binary` on pristine `v0.2.32`, and move the `/tmp` checkout to macOS Trash (`trash` or `mv` to `~/.Trash`).

2. **Update plugin Go unit tests in `plugins/gemini-decisions/tests/`**
   - `tests/test_gemini_decisions_protocol_test.go`:
     - Remove `resolved string` from both table structs and update both call sites to `TranslateSystemOneRequest([]byte(tc.body))`.
     - Remove the unreachable `"composite resolved model overrides client model"` row and deduplicate identical body rows (keep distinct non-duplicate accepted and rejected cases).
   - `tests/test_gemini_decisions_service_test.go`: keep Round 1 `"gemini-decision-2"` fallback, override, and negative tests intact.
   - `tests/test_gemini_decisions_handler_test.go`:
     - Keep Round 1 native and bridged `"gemini-decision-2"` tests intact.
     - Add one bridged explicit Composite `model_not_found` test using `serveOwnedSystemOne` and a rewritten body (`"public-decision"` -> `"gemini-decision-2"`, Gemini account unsupported for `"gemini-decision-2"`). Assert HTTP `404`, error type `"model_not_found"`, and model identifier identity (`strings.Contains(msg, "public-decision")` and `!strings.Contains(msg, "gemini-decision-2")`) without matching error prose.
   - Run `gofmt -w` on edited Go test files.

3. **Verify via `scripts/build.py` and hygiene checks**
   - `cd plugins/gemini-decisions && UPSTREAM_TAG=v0.2.32 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 scripts/build.py`
   - `UPSTREAM_TAG=v0.2.32 SUB2API_BUILD_PLATFORMS=darwin-arm64 python3 scripts/build.py` (parent root)
   - `git -C plugins/gemini-decisions diff --check`, `gofmt -l plugins/gemini-decisions/tests/test_gemini_decisions_*.go`, `git -C plugins/gemini-decisions status --short`, root `git status --short`.

## Review Gates and Rollback Points

- **Gate 1**: Independent AGY `inherit` review of revised planning artifacts before Stage 2 edits.
- **Gate 2**: Independent read-only `trellis-check` audit + independent unfiltered `python3 scripts/build.py` run after revised implementation.
- **Gate 3**: Fresh zero-context full-scope final audit before submodule and parent gitlink commits.
- **Rollback**: Revert modified patch and test files inside `plugins/gemini-decisions`.
