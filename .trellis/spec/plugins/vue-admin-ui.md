# Vue Admin UI

Apply [TypeScript](../languages/typescript.md) and [UI Rules](../ui/index.md) alongside these Sub2API frontend rules.

## Structure Vue 3 patches cleanly

Do not commit a checked-out upstream `frontend/` directory to the repository root.
Keep native admin UI edits inside plugin patches and place each file in its owning upstream `frontend/src/` folder.
Keep upstream `PascalCase.vue` filenames as framework-required exceptions, and keep `kebab-case.ts` only when editing existing upstream kebab-case files.

Write native admin components with `<script setup lang="ts">` and `<template>`.
Reuse native primitives (`AppLayout`, `HelpTooltip`, `UsageProgressBar`, `Icon`) and shared plugin components before creating new controls.
Declare typed `defineProps<...>()` with `withDefaults` and `defineModel<string>()`, and never mutate object props.

Do not add external npm packages to upstream `frontend/package.json` without explicit user approval.
Unmount every `@vue/test-utils` wrapper inside `try ... finally { wrapper.unmount() }` so tests never leak listeners.

## Align styling, localization, and accessibility

Pair every light-mode Tailwind text or surface class with an explicit `dark:` variant.
Keep English (`en`) and Chinese (`zh`) locale files structurally identical whenever user-facing text changes.

Bind form labels through `useId()` or stable IDs, and set `aria-hidden="true"` on decorative overlays.
Render inline form or script test failures with `role="alert"`.
Maintain `role="switch"`, `aria-expanded`, and `aria-controls` on collapsible settings cards and custom dropdown triggers.

## Guard state, types, and embedded iframes

Narrow untyped `account.extra` fields with explicit type predicates before reading them.
Check `!= null` instead of truthiness so zero balances and zero utilization render as valid data.
Keep draft fields and previews local, clearing previews synchronously (`flush: 'sync'`) when inputs or modal visibility change.

Guard every asynchronous reply with monotonic request counters, mount state, account ID, and refresh key before mutating reactive state.
Clone `account.extra` before setting or deleting plugin keys so sibling plugin namespaces survive.
Keep entered notification secrets in page memory only, never in `localStorage` or `sessionStorage`, and never resubmit unchanged masked secrets.

Resolve embedded root-relative URLs against `window.location.origin` and reject cross-origin results.
Scope relaxed inline-script CSP headers strictly to the embedded plugin route so global parent headers remain unchanged.

Wrong: check `if (usage.balance)` or overwrite `account.extra` with `{ plugin_key }`.
Correct: check `usage.balance != null` and clone `account.extra` before updating plugin keys.
