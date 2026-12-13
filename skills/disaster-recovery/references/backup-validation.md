# Backup & recovery validation

## What must be preservable

| Asset | Source of truth | Verification |
|---|---|---|
| Released code | git tag `vX.Y.Z` | tag exists, points to audited commit |
| Store package | preserved zip per submission | unzip + load unpacked works |
| User data schema | migration code + `schemaVersion` | rollback build reads it |
| Repo itself | remote + ≥1 local clone | fresh clone builds/loads |

## Pre-high-risk-release drill (MAJOR or data migration)

1. Check out previous stable tag in a scratch dir
2. Load unpacked → run core-flow smoke test
3. If migration involved: install current dev build → migrate → install previous tag build → verify data readable
4. Time it — if rollback takes >2h to verify, the plan is too slow; simplify

## Artifact integrity

- Zip hash recorded at submission (sha256 in release notes) — detects corruption/tampering
- Store packages kept ≥12 months or until superseded by 2+ versions
- Tags never deleted, even for yanked versions

## Repo resilience

- Remote (GitHub) is primary; local clone on maintainer machine is secondary
- CI mirror or scheduled `git bundle` backup for solo projects without CI
- `.gitignore` hygiene prevents accidental loss of needed files (but never ignore source!)

## Validation cadence

- Every MAJOR release: full drill
- Every MINOR: tag + artifact existence check (fast)
- Annually: fresh-clone build test + recovery plan review
