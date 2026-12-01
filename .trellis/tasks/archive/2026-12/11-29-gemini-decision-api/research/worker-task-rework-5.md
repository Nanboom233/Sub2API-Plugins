# Rework 5: round 3 review items

Read `research/final-review-gpt-3.md`. Fix all three items and one chief item.
Follow upstream `handler/gateway_systemone.go` and `service/gateway_systemone.go` exactly. Do not add abstractions.

1. B1. Response media type.
   The handler passes any upstream `Content-Type` to `c.Data`. An upstream `text/html` response can run script under the gateway origin.
   This endpoint is JSON-only. Always write `application/json`. Keep the upstream status and body bytes unchanged.
   Add a handler test with an upstream `text/html` 2xx response. Assert `application/json`.
2. Chief item. Success response headers.
   The handler compiles a response header filter on every request. Check what systemone does with upstream response headers on success.
   - If systemone writes no upstream headers, remove header forwarding and the per-request filter from Decisions.
   - If systemone uses a precompiled filter or another existing owner, reuse that owner.
   Report the upstream evidence. Keep `GeminiDecisionsForwardResult` fields minimal after this change. Remove `UpstreamHeaders` use if it becomes unused.
3. S1. Terminal error type.
   Stop reusing `GeminiCachedContentUpstreamError`. Add one small Decisions terminal error with status and body, modeled on `SystemOneUpstreamError`.
   The handler keeps response ownership.
4. N1. Switch budget test.
   Add a handler case with three eligible accounts, `maxAccountSwitches = 1`, and repeated failover errors. Assert exactly two upstream attempts. Extend an existing test if one fits.

## Gates

1. Re-export the patch. Keep zero test files in it and zero file overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in the plugin, then argument-free `python3 -B scripts/build.py` in the root.
5. Confirm all 20 binaries are newer than the last source edit. Move temporary trees to `~/.Trash`.

Add a "Rework 5" section to `research/implementation-report.md` with evidence, final line numbers, and before and after line counts.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/` or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
