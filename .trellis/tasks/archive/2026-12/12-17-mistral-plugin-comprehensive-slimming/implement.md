# Implementation Plan (Phase B — Round 2)
> Edit ONLY the 19 code/patch/test files + 3 gated backend spec paragraph splits after approval. Preserve 31 Phase A files. No backups. Go ONLY via `python3 -B scripts/build.py`. No `git commit`/`push`/`reset`.

1. **Read**: `research/followup-dataflow-and-design.md`, `research/phaseb-r2-plan-evidence.md`, `research/dataflow-and-abstraction-design.md`, and referenced specs.
2. **Specs (after approval)**: Apply §5 blank-line paragraph splits (`<= 6` sentences, 0 wording edits) to `backend/{api-key-quota,runtime-installation,gemini-decisions}.md`.
3. **Code & tests**: Apply Round 2 fixes per `design.md` §1–§6 (`gofmt -w`, `-U3` LF, 0 new named types, disjoint `M1..M6`, `M5->M1`, 0 coupling, `cnQuotaProber`/`UpstreamQuotaUsage.vue` props unchanged) across QE, MP, CC, GD.
4. **Verify**: Run §4 matrix (standalone/cross-order/16-patch, `gofmt -l`, split whitespace, OS audit), `UPSTREAM_TAG=v0.2.30 PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py`, frontend static + 5 host Vitest specs, extended PGlite 17.5 SQL harness, Darwin `arm64` smoke, fresh Chromium `1440x900 2x` captures (§4.7), and fresh Gate 2 (`gpt-6.3-astra xhigh`) + `get_context.py --mode packages`. Trash scratch dirs via `/usr/bin/trash`.
