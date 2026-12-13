---
name: disaster-recovery
description: Recover browser extensions from failed releases, corrupted state, bad data migrations, or lost artifacts — restore product behavior (not just code), preserve user data, validate recovery before high-risk releases. Use during release incidents, post-rollback verification, or when asked "how do we get back?". Escalation path after /release-management detects a problem.
---

# Disaster Recovery

> Skills referenced as `/product-analytics`, `/release-audit`, `/versioning`, `/testing`, `/engineering-audit` live in the sibling repo **Browser-Extension-Engineering-Standard**.

## Objective

Restore **product behavior** — not merely old code. A rollback that loses user settings, breaks stored data, or leaves orphaned content scripts is not a recovery.

## When to use

- Active release incident (broken live version)
- Post-rollback verification
- Pre-high-risk-release recovery drill
- Lost/corrupted artifacts or repo state

## When not to use

- Planned version rollback with no incident → `/release-management` procedures suffice
- Routine git mistakes on unpushed work → `/git-workflow` recovery paths

## Recovery layers (in order)

### Layer 1: Feature-level (minutes)

Flag off / config disable — see `/feature-management`. Zero data risk. Always try first.

### Layer 2: Code rollback (hours)

Per `/release-management` rollback-procedures.md Levels 2-3: revert commits, rebuild previous stable, resubmit as new version. **Store reality**: old code returns as a NEW version number.

### Layer 3: Data recovery (critical)

Bad `chrome.storage` migration, corrupted prefs, schema break:

- Schema-versioned storage (`<key>_schemaVersion`) enables read-both-formats recovery builds
- Backup strategy: `chrome.storage` export option for critical user data (documented, user-initiated)
- Worst case: recovery build ships with migration-reverse code + "reset to defaults" escape hatch clearly disclosed

### Layer 4: Artifact/repo recovery

- Release tags + preserved zips are the source of truth — never rebuild "approximately"
- Repo corruption: clone from remote; local-only work recovered via reflog → rescue branch
- Total remote loss: local clones on maintainer machines (documented in repo README — ensure at least 2 exist)

## Workflow

### 1. Stabilize first

Stop the bleeding: halt staged rollout %, pull broken listing if store allows, flag off the failing feature. Recovery planning happens AFTER stabilization.

### 2. Assess blast radius

- What broke? (feature, data, whole extension)
- Who's affected? (all users, one browser, one locale)
- Is user data corrupted or just code?

### 3. Choose layer

Smallest layer that fully restores behavior. Document why bigger layers weren't needed.

### 4. Execute + verify

- Apply recovery
- **Verify product behavior**, not just "it loads": core flows work, stored data intact, no orphaned injections on already-open tabs (content scripts from bad version may persist until reload — communicate or handle)

### 5. Post-incident

- Timeline + root cause documented
- What the rollback plan missed → update `references/recovery-plans.md` and the skill (CONTRIBUTING.md cycle)
- Regression test added for the failure mode (`/testing`)

## Rules

- Never delete the broken version's tag/artifacts during recovery — they're evidence
- Recovery builds get the same `/release-audit` (compressed timeline, but evidence still required)
- User communication: what broke, what to do (usually "update to X"), what data is safe — honest and prompt
- Every incident ends with a skill/plan update — that's how the standard improves

## Validation

- Core flows verified post-recovery (not just load)
- User data verified intact or migration path confirmed
- Incident report written; recovery plan updated
- Regression coverage added for the failure mode

## References

- `references/recovery-plans.md` — per-scenario playbooks
- `references/backup-validation.md` — drills and artifact integrity
