# Worker task 2: quota-extension FUNCTIONAL conflict audit vs Sub2API v0.2.26 (READ-ONLY on repo)

Callback terminal: t1t1. Only you run `hc send t1t1`; your subagents must never run `hc send`.

## Why

The user's main concern: does upstream v0.2.26 add or change behavior that functionally conflicts with
`plugins/sub2api-quota-extension`, even where hunks apply cleanly? Your first audit focused on textual
rejects and compile errors. Now audit semantics. 94 hunks applied cleanly; clean application does not
prove no conflict.

## Scope

Read every feature contract in `.trellis/spec/backend/api-key-quota.md` (sections: Default detection,
Scheduling synchronization, Identity changes and atomic writes, Script storage and results, Script runtime
and HTTP, Draft tests, Editor, Display and refresh) and the full patch
`plugins/sub2api-quota-extension/patches/quota-extension.patch`. Then review ALL 152 upstream commits in
v0.2.25..v0.2.26 (348997267d756eab5729bb6b78a275a15d18796a..9494105c7e350937a61bd78b3f913a5a10867f58),
not only the commits that caused rejects.

For each upstream commit touching any file, function, type, DB column, `extra` key, route, i18n key, Vue
component, or scheduler path that the quota patch touches or depends on, decide one of:

- **Duplicate feature**: upstream now does the same thing (e.g. its own API-key balance/usage probe, quota
  exhaustion scheduling, temp-unschedulable handling, usage windows, reset times, scripts). Two
  implementations would run, double-write, or fight.
- **Behavior conflict**: both apply, but upstream changes an assumption the plugin relies on, e.g.:
  scheduler eligibility / cache filtering (`filterSchedulerExtra`, scheduler snapshot keys), account repo
  locked merges and column lists, `extra` key names or cleanup on account update/duplicate/bulk update,
  `expires_at` handling, `UpdateWithAccountBillingSettings` / `AccountBillingSettingsUpdate` fields,
  upstream billing probe / group sync, `persistProbeFailure`, header overrides, HTTPUpstream / proxy / TLS
  behavior, `AccountUsageService` window/usage output (`WindowStats.UpstreamErrors`, float64 utilization),
  `AccountUsageCell.vue` / `UsageProgressBar.vue` / `accountUsageRefresh.ts` refresh and cache keys,
  Create/Edit account modals, admin account handler routes and DTOs, i18n keys, migrations.
- **Semantic shadowing**: plugin code still compiles and runs but upstream added a new path that bypasses
  it (new entry point, new scheduler branch, new refresh trigger, new write path that drops quota `extra`
  keys or skips the locked merge).
- **No conflict**: say why in one line.

Prove each non-trivial verdict with file:line on pristine v0.2.26 plus the patch line, and the upstream
commit SHA. Where a conflict is real, propose the minimal fix (exact hunk to change) and whether a plugin
test should cover it. Where tests could prove a suspected conflict, you may run focused tests in a temp
tree with the 5 rejected hunks merged as described in
`.trellis/tasks/11-29-adapt-plugins-v0-2-26/design.md` (temporary only, not written to the repo).

## Rules

- Edit nothing in the repo except your report. No commits, pushes, or credential use.
- Temp trees outside the repo. Clean up afterwards. Kill only process groups you started. `python3 -B`.
- Leave `.vscode/` untouched.

## Output

Write `.trellis/tasks/11-29-adapt-plugins-v0-2-26/research/v0-2-26-quota-functional-conflict-audit.md`
with: Method (commits reviewed, how filtered) / Conflict table (commit, area, verdict, evidence, fix) /
Duplicate-feature analysis / Write-path and scheduler-path analysis / Frontend refresh and display analysis /
Required plan changes / Residual risks. Then `hc send t1t1` a 3-line summary with the report path.
