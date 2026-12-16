# Implementation Plan & Delivery Record: Mistral ACP Pre-Creation Download & Tooltips

## 1. Delivered Scope

- `plugins/sub2api-mistral-provider`:
  - `patches/0002-runtime-install.patch`
  - `patches/0004-gateway-forwarding.patch`
  - `patches/0005-quota-account-policy.patch`
  - `patches/0006-admin-ui.patch`
  - `tests/test_mistral_acp_runtime_test.go`
  - `tests/test_mistral_handler_test.go`
  - `tests/test_mistral_account_ui.test.ts`
- `plugins/sub2api-quota-extension`:
  - `patches/quota-extension.patch` (`UsageProgressBar.vue` section only)
  - `tests/test_usage_cell.test.ts`
- Frozen untouched: `0001-platform-catalog.patch`, `0003-runtime-session.patch`, `wire.go`, `wire_gen.go`, `admin_service.go`, `admin_account.go`, `MistralAccountFields.vue`, committed build-kit files, and `.trellis/spec/*`.

## 2. Completed Implementation & Verification

1. Implemented backend install coordinator (`0002`), shutdown cancellation (`0004`), admin status/install endpoints (`0005`), modal download UI + teleported tooltip (`0006`), quota usage-bar teleported tooltip (`quota-extension.patch`), and Go/Vitest suites.
2. Completed Round 1 and Round 2 de-redundancy and concurrency-fix passes (6 structs / 2 new in `0002`, 1 coordinator mutex, 0 progress structs, 0 `flight` identifiers, braced `if`s, single-lock atomic upgrade-or-publish, intervening `PATH` recheck, marker-failure memoization, pre-promotion stage ownership, `remoteAttempted` at `client.Do`, exact `io.EOF`).
3. Passed combined `UPSTREAM_TAG=v0.2.29 PYTHONDONTWRITEBYTECODE=1 COPYFILE_DISABLE=1 python3 -B scripts/build.py` (exit `0`, 10/10 fresh binaries), 7 real Chromium `1440x900` 2x captures, and 28/28 independent zero-context audit.

## 3. Wrap-Up Checklist

1. Run `task.py validate` and verify task artifacts contain zero local absolute paths, LAN IPs, session IDs, or secrets.
2. Run independent read-only pre-commit hygiene and diff audit across both plugin submodules and task artifacts.
3. Obtain explicit per-commit approval (`git-commit`, GPG-signed per Git config, no `git push`) for `plugins/sub2api-mistral-provider`, `plugins/sub2api-quota-extension`, and parent submodule pointer updates.
4. Obtain explicit approval for `task.py archive` and `add_session.py`, then create a new task for comprehensive Mistral plugin slimming.
