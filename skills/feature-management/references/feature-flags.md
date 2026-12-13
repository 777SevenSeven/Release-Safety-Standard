# Feature flags for browser extensions

## Constraints specific to extensions

- **Offline-first**: flags must work with zero connectivity — local defaults, no remote dependency for core functions
- **No reviewer deception**: flags may gate user exposure; they must NOT hide permissions/data-collection/features from store review — that's a policy violation
- **Privacy**: flag evaluation itself shouldn't leak data
- **Storage quotas**: flags live in `chrome.storage.local` — keep the flag map small

## Implementation pattern

```js
// shared/flags.js
const DEFAULTS = {
  'feature.newPopup': false,      // experimental
  'feature.analyticsV2': true,    // rolled out
};

export async function isEnabled(name) {
  const data = await chrome.storage.local.get('featureFlags');
  const flags = { ...DEFAULTS, ...(data.featureFlags || {}) };
  return !!flags[name];
}
```

- Read flag at feature entry points (message handlers, UI render, injection decisions)
- Cache per session where the flag is stable; re-read on `storage.onChanged` if dynamic
- Flag names namespaced: `feature.<area>.<name>`

## Rollout patterns

- **Boolean**: on/off per user (options toggle or admin-set)
- **Percentage**: deterministic bucket — `hash(installId + flagName) % 100 < pct`; installId = random UUID created on first run (not fingerprint)
- **Locale/platform targeting**: allowed dimension (e.g., enable for `pt-BR` first) — document rationale

## Anti-patterns

- Remote flag that disables core function when server unreachable → violates offline-first
- Flag checked only in UI but not in background logic (half-gated feature = bugs)
- Flags without removal dates → flag debt accumulates
- Using flags to A/B test without `/product-analytics` instrumentation
