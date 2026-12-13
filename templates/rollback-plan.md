# Rollback Plan — vX.Y.Z (template)

**Release:** vX.Y.Z · **Date:** YYYY-MM-DD · **Risk level:** PATCH/MINOR/MAJOR

## Previous stable

- Tag: `vX.Y.Z-1` · Commit: `<sha>`
- Store version currently live: `<version>`

## Rollback paths (escalation order)

| Level | Trigger | Action | Time estimate |
|---|---|---|---|
| 1 — Feature flag off | Single feature broken | Disable `feature.<name>` flag | minutes |
| 2 — Hotfix | Small fixable bug | Branch from tag → fix → PATCH release | hours |
| 3 — Full rollback | Release worse than previous | Rebuild last stable as NEW version | day(s) |

## Data migration reversibility

- Schema changes: <none | description>
- Rollback build reads old schema: <yes/no — how>
- User data at risk: <none | description + mitigation>

## Store-side path

- [ ] Previous stable code packaged and ready as fallback
- [ ] Store rollback/halt mechanism identified per store
- [ ] User communication draft ready (what broke, what to do)

## Monitoring triggers (define BEFORE publish)

- Error/crash rate > ___ → investigate
- Core VVE rate < ___% of baseline → consider Level 1/3
- `feature_failed` rate > ___ → investigate
- Store review rejection → fix-forward (old version stays live)

## Drill status

- [ ] Level 3 path tested (required for MAJOR / data migrations)
- [ ] Rollback plan reviewed by: <name>
