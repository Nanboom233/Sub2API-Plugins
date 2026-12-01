# Rework 3: low-priority review items

Read `research/final-review-gpt-2.md`. It found no blocking defect. Fix its three nitpicks now.
Do not change runtime behavior.

1. N3. Put one field per line in the crowded event and result literals near patch lines 615 and 661. Check the whole patch for other crowded literals and fix them the same way.
2. N1. Extend the existing handler pricing test so `requested` and `channel_mapped` use different models and different prices. The test must fail if the two sources swap.
3. N2. Rename or comment the header test assertion as credential preservation. Native `ApplyHeaderOverrides` excludes Gemini accounts, so do not claim an effective override. Do not change override eligibility.

## Gates

1. Re-export the patch. Keep zero test files in it and zero overlap with the other three plugins.
2. Run standalone and four-plugin lexical `git apply --binary --check` and `git diff --check`.
3. Run `gofmt -d`, focused `go test -tags=unit`, and `go vet -tags=unit` on all five packages.
4. Run `UPSTREAM_TAG=v0.2.26 python3 -B scripts/build.py` in the plugin, then argument-free `python3 -B scripts/build.py` in the root.
5. Confirm all 20 binaries are newer than the last source edit. Move temporary trees to `~/.Trash`.

Add a short "Rework 3" section to `research/implementation-report.md`. Update the patch, test, and build numbers.
Do not commit, push, or create a remote repository. Do not edit `.trellis/spec/` or `.vscode/`.

## Callback

When done or stuck, report only to terminal `t1w2`:

```sh
hc send t1w2 '<two-line Chinese summary and the report path>'
```

Your subagents must never run `hc send`.
