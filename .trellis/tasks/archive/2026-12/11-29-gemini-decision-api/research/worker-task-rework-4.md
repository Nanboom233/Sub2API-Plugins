# Rework 4: structural refactor to the `systemone` shape

The user approved a structural refactor. Do not patch symptoms. Restructure the code.
Read first: the updated `prd.md` (R3, R5, R6, AC3, AC4) and `design.md` section 2 and 3. They define the target.
Model the service on upstream `service/gateway_systemone.go` and the handler on `handler/gateway_systemone.go`.
Verify every upstream claim below against pristine `v0.2.26` source before you rely on it.

## Target structure

1. One upstream attempt per selected account.
   Remove the same-account retry loop, the backoff timer, the `retry` ops event, the policy-stop retry logic, and the unreachable final return.
   The handler failover loop retries on other accounts, as systemone does.
2. The service never writes `c.Writer`.
   `ForwardDecisions` returns a result or an error. The handler writes every client response: the 2xx body with filtered headers, and terminal upstream errors with their status and body.
   Follow how `handler/gateway_systemone.go` writes responses from service results and errors. Reuse an existing upstream error type if one fits. Add a new type only if no existing type carries status and body.
3. One accepted-response failure path.
   A 2xx with a transport error, an unreadable or oversized body, a non-object body, or malformed usage records one fixed `response_error` event and returns one non-failover error. Keep the B3 rule: a complete body with valid usage returns a result after client cancellation.
4. Canonical model at the boundary.
   The handler strips `models/` once. Every later step uses the bare model.
   Use `clientRequestedUsageFields(c, channelMapping, model, result.UpstreamModel)` as systemone does. Delete the handler billing-key adjustment block.
   Change `getFallbackPricing` to an exact bare-name match, as `jev-latest` does.
   Parse the body model once. Remove the second `ExtractModel` call in the service. Rewrite the body only if the body `model` value differs from the upstream model.
   Simplify `ExtractModel` to the return values that callers still need.
5. One post-selection eligibility check.
   Keep `GeminiDecisionsExclusions` and the handler recheck. Remove the `IsGeminiDecisionsAccount` check inside `ForwardDecisions`. Keep the nonempty API key check.
6. Reuse upstream helpers.
   Use `mergeAccountIDSets` for the exclusion merge.
   Add `classifyNoAccountErrorFromGin` where systemone uses it on selection exhaustion.
7. Ops attribution.
   Every Decisions ops event carries `AccountName`, `ProxyID`, and `ProxyName`, as systemone does.
   After items 1 and 3, write each event literal once. Do not add a wrapper helper only to shorten literals.
8. Remove now-redundant `models/` stripping in the route seam, handler, and service only where the canonical boundary already covers it.
   Keep a strip only if a real upstream input path can still carry the prefix. Report the evidence for each kept strip.

## Tests

- Delete tests for same-account retry, backoff cancellation, policy-stop retries, and raw `models/` usage spelling. Remove `testing/synctest` if nothing needs it.
- Merge the two 400/413/422 service tests into one test.
- Update assertions so a `models/gemini-decision-1` request records and bills `gemini-decision-1`.
- Add or keep tests for: one attempt then failover on 429/5xx, terminal error status and body written by the handler, no handler write before failover, one `response_error` path for each accepted-response failure kind, usage after cancellation, and ops attribution fields.
- Keep the five flat suites. Keep the existing package annotations.

## Gates

1. Re-export the patch. Keep zero test files in it and zero file overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in the plugin, then argument-free `python3 -B scripts/build.py` in the root.
5. Confirm all 20 binaries are newer than the last source edit. Move temporary trees to `~/.Trash`.

## Report

Add a "Rework 4" section to `research/implementation-report.md`.
For each target item, give the evidence, the final line numbers, and removed line counts.
Report before and after counts: patch lines per file, test files lines, top-level tests and subtests.
Update the patch, test, and build sections.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/` or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
