# Worker task: Sub2API v0.2.26 upstream and patch audit (READ-ONLY on repo)

Callback terminal: t1t1 (send results with `hc send t1t1 "<short summary + report path>"`).
Do NOT let any of your own subagents run `hc send`; only you report, and only to t1t1.

## Context

- Repo: /Users/minami/Code/S/Sub2API-Plugins (root + submodules under plugins/: codex-candy-eval,
  gemini-signature-rectifier, sub2api-plugin-template, sub2api-quota-extension).
- Previous adaptation (v0.2.24 -> v0.2.25) is archived at
  .trellis/tasks/archive/2026-11/11-25-adapt-plugins-v0-2-25/ (prd.md, design.md, implement.md, research/).
  Read it first; reuse its audit method.
- Specs: .trellis/spec/backend/*.md, .trellis/spec/frontend/*.md, .trellis/spec/guides/*.md.

## Goal

Find out exactly what upstream Wei-Shaw/sub2api v0.2.26 breaks or enables for our plugins.

## Steps

1. Confirm upstream `releases/latest` tag is v0.2.26: tag object SHA, commit SHA, commit count and changed-file
   count over v0.2.25 (348997267d756eab5729bb6b78a275a15d18796a). Check backend/go.mod Go version and deps,
   frontend package.json / pnpm-lock.yaml diffs, and backend/cmd/server/VERSION content.
2. In a temporary directory outside the repo (clone pristine v0.2.26), for each plugin
   (codex-candy-eval, gemini-signature-rectifier, sub2api-quota-extension):
   - `git apply --binary --check` every patch standalone; list rejected hunks with file:line and the upstream
     commit that caused each.
   - Apply what applies, then run the same compile/static checks the build uses (go build / go vet -tags=unit,
     staged Go tests, check:i18n, vue-tsc --noEmit) and record failures with file:line and cause.
   - Also check the combined lexical application of all three plugins.
3. Upstream-intent simplification: list v0.2.26 upstream abstractions/helpers/fields that let us DELETE plugin
   patch code while keeping every documented contract in the specs. Also list tempting replacements whose
   contracts do NOT match (false simplifications). Give hunk / line estimates.
4. Peripheral scan: every place in root and the 4 submodules that pins v0.2.25 (all 5
   .github/workflows/build.yml, READMEs, test fixtures, .trellis/spec/backend/*.md). Report submodule gitlink
   state vs remote main.

## Rules

- Do not edit any file in the repo except your report. No commits, no pushes, no GitHub credential use.
- Run tests only in temporary directories; clean them up and kill only the process groups you started
  (never kill by process name). Do not create Python caches in the repo (use `python3 -B`).
- Leave untracked `.vscode/` untouched.

## Output

Write the report to
.trellis/tasks/11-29-adapt-plugins-v0-2-26/research/v0-2-26-upstream-and-patch-audit.md
with sections: Upstream facts / Per-plugin apply+compile results / Simplification candidates (with
contract proof) / False simplifications / Peripheral version pins / Open questions.
Use exact SHAs, file:line, counts. Then `hc send t1t1` a 3-line summary with the report path.
