---
name: feature-management
description: Manage feature lifecycle in browser extensions — feature isolation, feature flags compatible with offline/privacy/store constraints, staged exposure, deprecation paths. Use when building large features, gating experimental functionality, splitting work across branches, or retiring features. Ensures any feature can be disabled or reverted without breaking the product.
---

# Feature Management

> Skills referenced as `/product-analytics`, `/release-audit`, `/versioning`, `/testing`, `/engineering-audit` live in the sibling repo **Browser-Extension-Engineering-Standard**.

## Objective

Every significant feature is **isolated, flaggable, measurable, and reversible** — so a poorly-received feature can be turned off without reverting the whole release.

## When to use

- Building a large feature (UI overhaul, new mode, analytics v2)
- Anything experimental or audience-uncertain
- Splitting work across branches/PRs
- Deprecating or removing a feature
- Planning rollback at feature granularity

## When not to use

- Trivial fixes (a flag for a typo fix is overhead)
- Core product function — the thing the extension IS can't be "experimental"

## The three mechanisms

### 1. Feature isolation (structural)

- Feature lives behind a module boundary — own files, own message types, own storage keys (`feature_<name>_*`)
- No imports from core into feature code; feature registers itself
- Storage schema versioned — feature data removable independently
- Result: feature can be `git revert`ed or flag-disabled without collateral damage

### 2. Feature flags (runtime)

Flags for extensions must respect: offline-first (no remote kill-switch for essential functions), privacy (no telemetry just for flags), store policy (don't hide functionality from reviewers).

| Flag type | Storage | Use for |
|---|---|---|
| Compile-time constant | code | permanent on/off decisions |
| Local flag (default) | `chrome.storage.local` | user-facing toggles, gradual exposure |
| Rollout flag | storage + deterministic bucket | % rollout by install-id hash |
| Remote flag | **avoid for essentials** | only non-critical experiments, with local fallback |

See `references/feature-flags.md` for implementation patterns.

### 3. Deprecation path

Every feature ships with its exit plan: deprecation notice → migration path → removal version. See `references/feature-deprecation.md`.

## Workflow

### 1. Classify the feature

- **Core**: the product's reason to exist — no flag, highest testing bar
- **Standard**: normal feature — flag if rollback risk exists
- **Experimental**: uncertain reception — flag REQUIRED + VVE instrumentation + rollback criteria defined upfront

### 2. Isolate

Apply isolation rules: module boundary, namespaced storage keys, own i18n key prefix, own analytics events.

### 3. Gate

Wire the flag: default state per classification, UI surfaces respect it, background respects it. Flag state changes must not require reload where avoidable.

### 4. Measure

Experimental features MUST have VVEs defined (`/product-analytics`) before exposure — you can't evaluate what you didn't instrument.

### 5. Decide

After exposure window: promote (remove flag), iterate, or kill (flag off → deprecation → removal). Decision uses `/experimentation` criteria.

## Rules

- Experimental features never hide permissions, data collection, or functionality from store reviewers — flags gate USER-facing exposure, not reviewer visibility
- No remote flag may disable a core function (offline requirement)
- Flag debt is real: every flag needs an owner and a removal date
- Killing a feature = deprecation flow, not silent deletion — users get notice and data migration where applicable
- Feature branches map to flag boundaries where possible (`/git-workflow`)

## Validation

- Flag off → feature fully inert (no listeners, no storage writes, no UI)
- Flag on → feature works; flag off again → clean state, no residue
- Isolated storage keys removable without touching other features' data
- Rollback of the feature's branch/PR doesn't break `main`

## References

- `references/feature-flags.md` — implementation patterns for extensions
- `references/feature-isolation.md` — module/storage/message boundaries
- `references/feature-deprecation.md` — sunset flow
