# Feature isolation

Goal: any feature can be removed/reverted without touching other features.

## Code boundaries

```
src/
  features/<name>/        # self-contained feature module
    index.js              # public API: init(), teardown()
    ui/                   # its UI components
    storage.js            # its storage keys (prefixed)
    messages.js           # its message types (namespaced)
  core/                   # shared infra: i18n, storage helpers, messaging
```

- Feature exposes `init(ctx)` / `teardown()` — core calls these, feature never imports core internals beyond the ctx API
- Message types namespaced: `<feature>.<action>` (`analytics.track`, `popup.render`)
- i18n keys prefixed: `<feature>_<key>`
- Styles scoped under a root class/attribute — no global CSS leaks

## Storage isolation

- Keys prefixed: `feature_<name>_<key>` in `chrome.storage.local`
- Schema versioned per feature: `feature_<name>_schemaVersion`
- Migration code lives inside the feature module

## Lifecycle hooks

```js
// core registry
features = {
  newPopup: { flag: 'feature.newPopup', init, teardown },
};
// on flag change: teardown() then init() — or leave inert
```

## What isolation buys

- `git revert` of feature branch touches only `features/<name>/` + registration line
- Flag off = `teardown()` ran: listeners removed, timers cleared, UI unmounted
- Storage cleanup possible: delete `feature_<name>_*` keys on removal (with user-data care — export/migrate first if data matters)
