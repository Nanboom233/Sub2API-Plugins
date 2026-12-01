# Independent Anti-Redundancy & Full Active-Spec Compliance Audit (Codex GPT-6.1-Sol high)

Target worker: `t2kj` (`GPT-6.1-Sol high`, check-only)
Callback terminal: `t1w2` (`hc send t1w2 '...'`)
Repo root: `/Users/minami/Code/S/Sub2API-Plugins`

## Rules
- **STRICTLY READ-ONLY** on all code, tests, specs, `.vscode/`, and `README.md`.
- Write ONLY your audit report to `.trellis/tasks/11-29-gemini-decision-api/research/spec-redundancy-audit-gpt.md`.
- Do NOT re-run Go builds or the 5-minute Go test suite (zero code changed since `07:03:15` and your `bridge-recheck3-gpt.md` PASS). Keep this audit fast and purely static/analytical.
- Do NOT run `git commit`, `git push`, or authenticated Git operations.
- Do NOT let any subagent run `hc send`. Only you run `hc send t1w2 '...'` when done.

## Scope

### Part 1: Deep Anti-Redundancy & Bloat Audit (Production Patch + 5 Test Suites)
Read ALL 1,357 lines of `plugins/gemini-decisions/patches/gemini-decisions.patch` and ALL 2,473 lines of the 5 `plugins/gemini-decisions/tests/test_gemini_decisions_*_test.go` files. Check ruthlessly for:
1. Repeated normalization/stripping (`strings.TrimPrefix(..., "models/")`, `strings.TrimSpace`), repeated context lookups, or repeated validation across layers (e.g., `requestedBillingModel` vs `OriginalModel` vs `ChannelMappedModel`, `resolvedModel`, `upstreamModel`).
2. Dead/unreachable branches, single-call wrappers, redundant parameters, unnecessary exports, or over-defensive fallbacks (e.g., `if upstreamModel == ""` in `ForwardDecisions`, `effectiveModel == ""` in `resolveDecisionsUpstreamModel`, etc.).
3. Test-suite bloat & duplicate fixtures/helpers across all 2,473 lines / 63 top-level tests (repeated stub repos/servers, duplicate setup boilerplate, or tests covering identical paths).
4. Code hygiene: contract comments, crowded multi-statement lines, braceless blocks, cross-domain coupling (`typesafe` import, `gateway_forward.go` hooks).

Classify every finding strictly into:
- **Cuttable / Real Redundancy** (exact file:line, estimated lines saved, whether production or test, whether worth fixing now or minor/cosmetic).
- **Audited & Earned** (not redundant; why the boundary earns its lines).

### Part 2: Full Spec Compliance Audit Across ALL Active `.trellis/spec/` Docs
Read EVERY active spec in `.trellis/spec/backend/` (`index.md`, `directory-structure.md`, `gemini-decisions.md`, `minimal-linux-delivery.md`, `error-handling.md`, `logging-guidelines.md`, `quality-guidelines.md`, `database-guidelines.md`) and `.trellis/spec/guides/index.md` (+ any other files under `.trellis/spec/guides/`).
Audit:
1. **Code & delivery vs ALL active backend specs**: directory layout, flat tests, upstream fixture patch rule (`directory-structure.md:85`), build kit & delivery rules, error-handling & cancellation rules, logging privacy & ops visibility rules, database zero-touch rule, quality/commit rules.
2. **Newly synced specs (`gemini-decisions.md`, `directory-structure.md`, `index.md`) vs actual code**: verify EVERY signature, constant, error var, file count, edited-file description, billing/restriction/error contract, test count (63 top-level / 2,473 lines), and relative markdown link against `gemini-decisions.patch` and `tests/`. Flag ANY stale claim, missing nuance, or subtle mismatch (e.g., `billing_model_source=upstream` restriction vs `RecordUsage` billing nuance!).
3. **STE Documentation Rules** (`.trellis/spec/backend/index.md:76-81` & `.trellis/spec/guides/index.md`): verify 0 semicolons, 0 contractions/apostrophes outside code, descriptive <=25 words, instruction <=20 words, paragraph <=6 sentences, active voice, one name per concept across the modified/added spec docs.
4. **Task manifest consistency**: check `.trellis/tasks/11-29-gemini-decision-api/{task.json,prd.md,design.md,implement.md,implement.jsonl,check.jsonl}` for broken JSONL paths, stale counts, or conflicting claims.

## Output Format
Write `.trellis/tasks/11-29-gemini-decision-api/research/spec-redundancy-audit-gpt.md` with:
1. Overall Verdict (`CLEAN` / `MINOR_FINDINGS` / `VIOLATIONS`)
2. Anti-Redundancy Audit (Production Patch + Test Suites)
3. Full Active-Spec Compliance Matrix (one row per spec file + STE + task manifests)
4. Recommended Action (whether any edit is genuinely worthwhile or if all items are minor/clean)

Then run `hc send t1w2 '...'` with a concise factual summary.
