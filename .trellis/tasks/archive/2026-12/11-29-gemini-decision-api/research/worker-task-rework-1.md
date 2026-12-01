# Rework: plugins/gemini-decisions after independent review

An independent read-only review returned FAIL. Fix every item below in the patch and tests.
Verify each finding against pristine `v0.2.26` source first. If a finding is wrong, keep the code and record the evidence in your report.
Align behavior with `gateway_systemone.go` and `ForwardNative` unless the task specs say otherwise. Do not add new abstractions.

Patch line numbers refer to the current `plugins/gemini-decisions/patches/gemini-decisions.patch`.

## Blocking

1. Client errors and account state (`patch:647-652`).
   `finalErrorPolicy` runs before the 400/413/422 check. A temp-unschedulable rule can disable a healthy account on bad client input.
   Short-circuit 400/413/422 before `finalErrorPolicy` and `handleGeminiUpstreamError`, as `gateway_systemone.go:151-159` does.
2. Client error body. Confirm what the client receives on terminal 400/413/422 and other terminal non-failover errors.
   The client must receive the upstream Google status and error JSON, as native and systemone paths do. Remove fixed replacement messages.
   Record the ops error with the sanitized upstream message (`setOpsUpstreamError` / `ExtractUpstreamErrorMessage`), as `recordGeminiNativeUpstreamError` does. Never log the raw body.
3. Failover body (`patch:672-675`). `UpstreamFailoverError.ResponseBody` is a fixed string.
   Pass the real `respBody`. `handleGeminiFailoverExhausted` and `errorPassthroughService.MatchRule` need it.
4. Transport error (`patch:608`). Pass the real `transportErr` to `handleUpstreamTransportError`.
   The synthetic error breaks `classifyUpstreamTransportError` and temp-unschedulable handling.
5. Transport retry policy (`patch:604-607`). The service retries the same account after a transport error.
   Match `ForwardNative` (`gemini_messages_compat_service.go:1299-1317`): return `handleUpstreamTransportError` at once. Do not resend an indeterminate POST on the same account.
6. Cached-token billing (`patch:319-320`, `patch:443-445`). `CacheReadPricePerToken` is zero in the fallback price.
   Google bills all Decisions input at $0.10 / 1M with no cache discount. Set the cache-read price to the same input price.
7. Prefixed model pricing (`patch:244`, `patch:642`). With `"models/gemini-decision-1"`, `ForwardResult.Model` keeps the prefix.
   Channel and group pricing lookups do not strip `models/`, so configured prices are skipped.
   Use the bare canonical model for billing lookup. Keep the raw client model in the requested-model usage field.

## Should fix

8. Body read errors (`patch:65-72`). Use `handleRequestBodyReadError(c, reqLog, err)` as `gateway_systemone.go:59` does.
   This restores 408 and memory-budget 503 responses.
9. Prompt snapshot (`patch:397-399`). It re-marshals the decoded document only so `ExtractText` can decode it again.
   Remove the double conversion. Keep one shared text extractor for moderation and prompt audit.
10. Rate-limit inputs (`patch:652-659`). Pass the real body for 403 as the native helper expects.
    Remove the `s.accountRepo != nil` gate if the native path does not use it.
11. Profit-veto exhaustion (`patch:192`). Call `markOpsRoutingCapacityLimited(c)` as `gemini_v1beta_handler.go:728` does.
12. Usage record failure log (`patch:254`). Add `zap.Error(err)` as `gateway_systemone.go:288` does, if the error carries no private data.
13. Proxy check (`patch:558`). Match `gateway_systemone.go:62` for `ProxyID` and `Proxy`.
14. Call `ParseUsage` only after the read error check (`patch:623-624`).
15. Add the `//go:build unit` tag to `test_gemini_decisions_protocol_test.go` if the other suites use it.

Leave the `"gemini_decisions"` protocol literal as it is. Do not add a shared constant.

## Tests

The service fixture leaves `rateLimitService` and `accountRepo` nil. This hid items 1 to 4.
Add focused assertions with real wiring:

- A temp-unschedulable rule on 400 does not change account state. The same rule on 5xx does.
- Terminal 400/413/422 passes the upstream Google error JSON and status to the client.
- `UpstreamFailoverError.ResponseBody` equals the upstream body.
- A transport error fails over without a second request to the same account.
- Fallback pricing with `CacheReadTokens > 0` charges $0.10 / 1M for cached tokens.
- A group or channel price on `gemini-decision-1` applies when the client sends `models/gemini-decision-1`.
- Fix the `Platform: "anthropic"` fixture in the price test if it does not reflect a real Decisions account.

## Gates

1. Re-export the patch. Keep zero test files in it and zero overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in the plugin, then argument-free `python3 -B scripts/build.py` in the root.
5. Confirm all 20 binaries are newer than the last source edit. Move temporary trees to `~/.Trash`.

Update `research/implementation-report.md` in place. Add one section per item with the evidence and the final line numbers.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/` or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1t1`:

```sh
hc send t1t1 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
