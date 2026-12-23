# Sub2API Plugins Rules

These rules cover Sub2API-Plugins architecture, build delivery, persistence, UI extensions, and plugin invariants.

## Pre-Development Checklist

- Read [Delivery and Patches](delivery-and-patches.md) for submodule layout, `scripts/build.py`, patch hygiene, licenses, and installers.
- Read [Persistence and Runtime](persistence-and-runtime.md) for `accounts.extra`, `history.json`, SQL migrations, retries, and shutdown.
- Read [Vue Admin UI](vue-admin-ui.md) for patched Vue 3 views, translations, and embedded iframe guards.
- Read the guardrail for the affected plugin: [Codex Candy Eval](codex-candy-eval.md), [Gemini Plugins](gemini-plugins.md), [Quota Extension](quota-extension.md), or [Mistral Provider](mistral-provider.md).
- Read the shared base layers: [Engineering](../engineering/index.md), [Build](../build/index.md), [Guides](../guides/index.md), and [UI](../ui/index.md).

## Quality Check

Check changed code against the affected plugin guardrail and shared base guidelines.
Verify builds and tests through `python3 scripts/build.py`.
An index points to guidelines. It does not replace their contents.
