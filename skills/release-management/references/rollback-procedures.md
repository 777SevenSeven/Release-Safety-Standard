# Rollback procedures

Ordered by blast radius — try the smallest reversal first.

## Level 1: Feature-level rollback (preferred)

Disable just the bad feature without touching the release:

- Feature flag off (see `/feature-management`)
- Config kill-switch in `chrome.storage` defaults
- Revert the feature's commit only (`git revert <sha>`), keep the rest

Works when the feature is isolated (`/feature-management` isolation rules make this possible).

## Level 2: Hotfix release

Bug affects current version but previous version is also affected or fix is small:

1. Branch from the released tag
2. Fix + test + `/release-audit`
3. Bump PATCH, submit to stores
4. Monitor

## Level 3: Full version rollback

Current release is worse than previous stable:

1. Identify last stable tag (`vX.Y.Z-1`)
2. On a recovery branch: revert the release's merge/commits OR reset version fields to previous stable code
3. **Store path**: you cannot "unpublish" a version — submit the previous stable code as a NEW version (higher number, e.g., 8.7 containing 8.5's code) with changelog noting the rollback
4. Preserve user data: check storage migrations — if new version migrated data format, the rollback build must read BOTH formats or migrate back
5. Monitor post-rollback metrics vs. the bad version's baseline

## Data migration reversibility

Before any release that changes `chrome.storage` schemas:

- Write the migration as reversible (keep `schemaVersion` field)
- Rollback build reads current AND previous schema
- Test: install new → migrate → install rollback build → verify data intact

## Git rules

- `git revert` for shared/published history — creates inverse commit, preserves history
- `git reset` ONLY on local unpushed branches
- Never force-push `main` or shared branches
- Never delete tags of published versions
