---
name: release-management
description: Manage the full release lifecycle for browser extensions — release strategy, staged rollouts, release freeze, rollback procedures, post-release monitoring. Use when planning a release, during release freeze, when a release underperforms or breaks, or when asked "can we revert this?". Works with /versioning (semver mechanics) and /release-audit (go/no-go gate).
---

# Release Management

> Skills referenced as `/product-analytics`, `/release-audit`, `/versioning`, `/testing`, `/engineering-audit` live in the sibling repo **Browser-Extension-Engineering-Standard**.

## Objective

Every release is planned, gated, monitored — and **every release has a tested path back**. Restoring a previous version means restoring *product behavior*, preserving user data, and reverting features without breaking others — not just checking out an old commit.

## Boundary

- `/versioning` — semver mechanics: bump type, manifest sync, changelog, tags
- `/release-audit` — the go/no-go gate this skill's outputs feed
- This skill — strategy, freeze, rollback, monitoring

## When to use

- Planning or executing a release
- Entering/exiting release freeze
- A released version underperforms or breaks (rollback decision)
- Post-release monitoring and rollback criteria checks

## When not to use

- Semver/changelog mechanics alone → `/versioning`
- Pre-release go/no-go → `/release-audit`

## Workflow

### 1. Release strategy per version

- Classify: PATCH (fix), MINOR (features), MAJOR (breaking) — per `/versioning`
- Staged rollout where the store supports it (Chrome Web Store % rollout, AMO gradual rollout) for MINOR/MAJOR
- High-risk releases (data migrations, permission changes, core-flow rewrites): smaller blast radius first

### 2. Release freeze

When release prep starts:

- No new features enter without explicit approval
- Only justified fixes merge
- Candidate build passes final `/release-audit` + full test battery
- Artifacts preserved (tag + store package)
- Exit freeze only after publish approval + post-release smoke check

### 3. Rollback readiness — before publishing

Document (template: `templates/rollback-plan.md`):

- Previous stable tag
- Revert path: `git revert` (preferred — preserves shared history) vs store-side rollback vs hotfix release
- **Store reality**: reverting code on Git does NOT roll back the store listing — published versions need a new corrective submission
- Data migration reversibility: can stored data (`chrome.storage`) be migrated back?
- Feature-level rollback: can the bad feature be disabled (flag/revert) without reverting the whole release?

For high-risk releases: **test the rollback before shipping** — verify the previous tag loads and core flows work.

### 4. Post-release monitoring

Watch for the rollback window (first 48-72h typically):

- Store review status + any rejection
- Crash/error signals (Sentry or equivalent if instrumented)
- `/product-analytics` metrics vs. baseline: VVEs, success rate, feature failures — regression triggers defined BEFORE release
- User reviews mentioning breakage

### 5. Rollback decision

Triggers (define thresholds pre-release): error-rate spike, VVE drop beyond threshold, critical bug reports, store rejection of hotfix.

Execute per the rollback plan: feature-flag off → hotfix release → or full revert + resubmit. Record what happened and why — feeds `/experimentation` rollback criteria and skill improvements.

## Rules

- `git revert` preferred over `reset`/`rebase` on shared/published history — never force-push shared branches
- Never delete stable version tags or published artifacts
- Every MAJOR and every data-migration release MUST have a tested rollback plan
- Store rollback ≠ git rollback — plan the store-side path explicitly
- Rollback decisions are evidence-based (metrics + bug reports), not vibes
- All failed checks and unresolved risks get reported — never hidden in a release note

## Validation

- Rollback plan exists and names the previous stable tag
- For high-risk releases: rollback path was actually tested
- Post-release metrics compared against pre-defined baseline
- If rolled back: incident documented, criteria recorded

## References

- `references/release-strategy.md` — versioning→release mapping, staged rollouts
- `references/rollback-procedures.md` — step-by-step revert/hotfix/store-rollback paths
- `references/release-validation.md` — pre-publish checklist beyond `/release-audit`
