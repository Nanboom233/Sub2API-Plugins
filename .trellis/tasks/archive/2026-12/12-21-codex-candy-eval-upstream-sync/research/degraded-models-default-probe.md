# Degraded-removed models default - source anchor probe

Scope: read-only survey of every default-list occurrence. No code changed.

## 1. Single source of truth (Go backend)

Default list is defined once. Exact literal and order:

```
["gpt-6.1-sol", "gpt-6-sol", "gpt-5.6-sol", "gpt-6-astra", "gpt-6.1-terra", "gpt-6.2-sol"]
```

- Field: `inspection_settings.go:28` (`0005-inspection.patch:926`), tag `degraded_remove_models`.
- `DefaultInspectionSettings()`: file `codexeval/inspection_settings.go:40-44`, literal at `:44` (`0005:938-942`). No other list literal exists in patches/tests except fixtures.
- `NormalizeModels()`: `inspection_settings.go:86-107` (`0005:984-1005`).
  - `:94-95`: `nil` slice -> copy of `DefaultInspectionSettings().DegradedRemoveModels`.
  - `:97-106`: `TrimSpace` each entry, dedup first-seen order; relative order preserved.
  - Edge: unlike `normalizePatternSlice` (`:46-60`, drops empties), model normalization keeps one empty string. Read path returns it; `Validate` (`:121-124`) rejects it on update.
- `Validate()` calls `ValidInspectionRemovalModel` (`:109`), rejecting `*?` wildcards, `blacklist`, invalid names.
- Runtime inspector fallback: `inspection.go:99` (`0005:105`) uses `DefaultInspectionSettings()`.
- Removal consumption: `codex_inspection_models.go:55` (`0005:1409`) loops `settings.DegradedRemoveModels`.

## 2. Frontend JS does NOT duplicate the list

- `web/inspection.js` (`0006:1442-2002`) has no default model literal.
  - `:44` (`0006:1491`): applies GET value to hidden field, `JSON.stringify(value || [])`.
  - `:80` (`0006:1527`): `inspectionRemovedModels()` parses hidden field.
  - `:87` (`0006:1534`): renders tags from that field only.
  - `:488` (`0006:1935`): PUT body emits the full parsed list from the form.
- `ui.html` (`0006:2867`): hidden input initial value `[]`, overwritten by GET. Neutral placeholder, not a default copy.
- `web/app.js` (`0006:108`): `DEFAULT_MODEL = "gpt-6.1-sol"` is the single-test model default, not the degraded-removal list.
- GET response is backend-seeded: handler `codex_inspection_handler.go:138-144` (`0005:1222-1228`) returns `s.Public()`; `Public()` only clears secrets (`inspection_settings.go:113-117`, `0005:1011-1015`), so `DegradedRemoveModels` defaults reach a fresh UI.

## 3. Persisted settings vs fresh/empty settings

`service/codex_inspection_settings.go` (`0005:1495-1552`):

- `GetCodexInspectionSettings`: `:22-53` (`0005:1495-1526`).
  - `:23-24`: seed `out` and key set from `DefaultInspectionSettings()`.
  - `:29`: `GetMultiple` on `codex_eval_inspection_*` keys.
  - `:33-40`: overlay only keys that exist; invalid JSON tolerated only for `include_patterns`/`exclude_patterns`/`test_type` (`:35`).
  - `:41-44` (`0005:1514-1517`): marshal merged map; `:45-47` (`0005:1518-1520`) unmarshal; `:48-50` priority fallback; `:51` `NormalizeModels()`.
- `UpdateCodexInspectionSettings`: `:55-79` (`0005:1528-1552`).
  - `:56` normalizes; `:71-73` writes **every** field via `inspectionSettingValues(next)`, not just dirty ones.

Behavior matrix:

| Stored state | Result after default constant changes |
|---|---|
| Key absent (fresh/empty DB) | New defaults appear (seeded at `:23`). |
| Key `null` | New defaults (nil -> `:95`). |
| Key `[]` | Stays empty; defaults do NOT reappear. |
| Key custom list | Unchanged except trim/dedup. |
| Any prior UI/API save | Old list is pinned in DB because Update writes all fields; new defaults never reach it. |

UI consequence: autosave fires on any edit (`inspection.js:464-470`, `0006:1910-1916`) and PUT includes all named fields (`:489`), so toggling any unrelated setting persists the then-current default list.

Precedent/contract: archived task `10-30-inspection-settings-attribution` design.md:32 and prd.md:185 record the rule "append default; saved custom and empty lists retain their values" (AC1 verified).

## 4. Tests pinning the list

- `tests/test_service_codex_inspection_settings_test.go`
  - `:105`: `reflect.DeepEqual` against the exact ordered 6-model default.
  - `:114`/`:142`: `[" gpt-6-sol ", "custom/model", "gpt-6-sol"]` -> `["gpt-6-sol","custom/model"]` (trim, dedup, order).
  - `:153-162`: explicit `[]` survives update/read (must not select defaults).
  - `:145-151`: invalid removal names rejected before writes.
- `tests/test_ui.cjs`
  - `:19-20`: `settings()` fixture duplicates the exact default list (manual copy).
  - `:523`: rendered tags equal fixture list.
  - `:297`, `:582`: PUT body carries the whole list; not default assertions.
- `tests/test_codexeval_inspection_test.go:535`: asserts `DegradedRemoveModels[0] == "gpt-6.1-sol"`; settings built from `DefaultInspectionSettings()` at `:561`. Breaks if the first entry changes.
- `tests/test_service_codex_inspection_models_test.go:133,166,176`: override the list to non-default values; no default literal.
- `tests/test_admin_codex_inspection_handler_test.go:98`: verdict default only, no list.

## 5. Other plugins / specs

- No other plugin defines the default list (Mistral's `degraded_reason` / degraded-status references in `sub2api-mistral-provider/patches/0005-quota-account-policy.patch` and `0006-admin-ui.patch` are unrelated).
- `.trellis/spec/backend/native-inspection.md:58` previously listed the 6 hardcoded model names; per explicit user approval, it is cleaned to reference `DefaultInspectionSettings` without enumerating volatile model names. No other `.trellis/spec/` file mentions the list. `README.md:125` documents the setting in prose only.
- Archived `10-30-inspection-settings-attribution` records the default list change policy ("append default; saved custom and empty lists retain their values").

## 6. Change checklist

1. Edit only `0005-inspection.patch` `DefaultInspectionSettings()` (`codexeval/inspection_settings.go:40-44`, patch lines `938-942`) to append `"gpt-6.1-astra"`, `"gpt-6.2-astra"`, `"gpt-6.3-astra"`.
2. Update `tests/test_service_codex_inspection_settings_test.go:105` ordered 9-model expectation.
3. Update `tests/test_ui.cjs:20` fixture to the 9-model list.
4. Keep `tests/test_codexeval_inspection_test.go:535` untouched (index 0 stays `"gpt-6.1-sol"`).
5. Clean `.trellis/spec/backend/native-inspection.md:58` to reference `DefaultInspectionSettings` without hardcoding model names (user-approved).
6. No frontend default-list edit needed in `0006-evaluation-ui.patch`.
