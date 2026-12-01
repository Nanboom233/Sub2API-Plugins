# Rework 2: plugins/gemini-decisions after final GPT review

Read `research/final-review-gpt.md` first. The chief has decided each item below.
Verify each claim against pristine `v0.2.26` source before you change code.
Keep the plugin aligned with `gateway_systemone.go` and native Gemini routes. Do not add new abstractions.

## Decisions

### B1: Rejected as written. Revert to native diagnostics.

The backend spec `logging-guidelines.md` requires the actual upstream status and error for supplier failures.
It also states that the repository has no universal redaction layer.
The design phrase "never log prompt text" meant that Decisions must not add new logs of credentials, request bodies, or prompts.
It did not require Decisions to bypass shared ops middleware that every gateway route inherits.

Required change:

1. Remove the direct private `handle403` call from rework 1.
   Use the same account-state helper path as `gateway_systemone.go` for every non-client error status.
2. Keep the inherited `opsErrorLogger` route behavior unchanged.
3. Keep sanitized upstream messages in ops context, as native Gemini does.
4. Keep the rule: Decisions code adds no log field with the API key, the request body, or prompt text.
5. Update or remove tests that assert the custom 403 path. Keep the Cloudflare and authentication account-state assertions if the native helper supports them.

If systemone uses a different helper than the native Gemini route, follow systemone and report the evidence.

### B2: Verify first, then fix only the real gap.

Trace how the native Gemini handler and `gateway_systemone.go` give `RecordUsage` the billing model for each channel billing source: `requested`, `channel_mapped`, and `upstream`.

- If native routes resolve `upstream` correctly through a field Decisions does not set, set that same field in Decisions.
- If native routes have the same behavior as Decisions, keep native behavior and report the evidence. Do not invent a Decisions-only billing rule.

Simplify the rework-1 handler normalization if a native field already covers it.
Keep the raw client spelling in the requested-model usage field.
Add a test for `upstream` with a different account-mapped price only if Decisions now handles it.

### B3: Accepted.

After a complete 2xx body read, client cancellation must not drop billable usage.
Match `gateway_systemone.go:77` and `:94`. Return the usage result so the handler submits the mandatory usage task.
For an unreadable accepted response, record a fixed `response_error` before returning cancellation.
Never replay either case. Apply the same order to the 2xx-with-transport-error branch.
Add a deterministic test: the reader cancels the context after it delivers a complete usage body.
Assert one upstream call and one mandatory usage record.

### S1: Accepted.

Reject a non-object 2xx body (for example `null`) at the usage metadata boundary.
Treat it as a malformed accepted response: body-free `response_error`, no replay.
Do not validate the answer schema.

### S2: Accepted.

Use `testing/synctest` for the backoff cancellation test and the retry-success test.
Remove wall-clock waits. Do not add a production timer interface.

### N1: Accepted.

Put one `RecordUsageInput` field per line, as `gateway_systemone.go:267` does. Split the long log chain.

### S3: Chief-owned. Do not edit `.trellis/spec/`.

## Gates

1. Re-export the patch. Keep zero test files in it and zero file overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in the plugin, then argument-free `python3 -B scripts/build.py` in the root.
5. Confirm all 20 binaries are newer than the last source edit. Move temporary trees to `~/.Trash`.

Add a "Rework 2" section to `research/implementation-report.md` with one entry per item, evidence, and final line numbers.
Update the patch, test, and build sections that changed.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/` or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
