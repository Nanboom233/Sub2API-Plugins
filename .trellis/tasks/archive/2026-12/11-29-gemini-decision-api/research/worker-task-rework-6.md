# Rework 6: final surgical cleanup

Keep all existing architecture and contracts intact. Apply only the five small items below.
Verify `s.readUpstreamErrorBody(resp)` in pristine `v0.2.26` (`backend/internal/service/gemini_messages_compat_service.go`) before changing code.

## Items

1. Use `s.readUpstreamErrorBody(resp)` for non-2xx error responses in `gemini_decisions_service.go`.
   - Keep `ReadUpstreamResponseBody` strictly in the `accepted` (2xx) branch.
   - In the non-2xx branch, read via `s.readUpstreamErrorBody(resp)` and close `resp.Body` immediately (whether or not `readUpstreamErrorBody` closes it, ensure `resp.Body.Close()` always runs once before returning).
   - Keep `if ctx.Err() != nil { return nil, ctx.Err() }` right after reading/closing the non-2xx body so client cancellation does not mutate account state.
   - Remove the `if responseErr != nil { return nil, fmt.Errorf("read Decisions error response: %w", responseErr) }` branch (`patch:681-683`) so terminal non-2xx errors return `*GeminiDecisionsUpstreamError` instead of falling back to local HTTP 502.
   - Add a focused service test proving an oversized 400 error body (> 512 KiB) returns `*GeminiDecisionsUpstreamError` with status 400 (bounded body) and does NOT set ops status to 502. Keep the 503 unreadable-body failover test passing.
2. Remove cross-domain coupling to `IsSystemOneRequestErrorStatus` (`patch:665`).
   - Replace `!IsSystemOneRequestErrorStatus(resp.StatusCode)` with an inline check for 400, 413, and 422 (`http.StatusBadRequest`, `http.StatusRequestEntityTooLarge`, `http.StatusUnprocessableEntity`).
3. Clean up dead counter fields in `test_gemini_decisions_service_test.go` (`:53-54`, `:76-84`).
   - Either assert `rateLimitCalls` on the 429 case and `overloadCalls` on the 529 case, or remove any unasserted counter field while keeping the no-op `SetRateLimited` and `SetOverloaded` methods. Zero dead fields may remain.
4. Add `//go:build unit` (with blank line before `// sub2api-package:` or matching the other 3 suites) to `test_gemini_decisions_routes_test.go` and `test_gemini_decisions_prompt_audit_test.go` so all five flat suites are tagged consistently.
5. Add one-line Go contract comments to `EndpointGeminiV1BetaDecisions`, `GeminiDecisionsForwardResult`, and `GeminiDecisionsUpstreamError`.

Do NOT touch the two 6-line billing error blocks in `gemini_decisions_handler.go`, the two sorted-key loops in `decisions.go`, or the five `TrimPrefix(..., "models/")` sites.

## Gates

1. Re-export `plugins/gemini-decisions/patches/gemini-decisions.patch`. Keep zero test files in it and zero file overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in `plugins/gemini-decisions`, then argument-free `python3 -B scripts/build.py` in the parent repository.
5. Confirm all 20 binaries are strictly newer than the latest source edit. Move temporary trees to `~/.Trash`.

Add a concise "Rework 6" section to `research/implementation-report.md` with evidence, final line numbers, and before/after counts.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/`, root `README.md`, or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
