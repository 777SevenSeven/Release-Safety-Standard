# Release strategy

## Version class → release posture

| Bump | Risk | Rollout | Rollback plan depth |
|---|---|---|---|
| PATCH | Low | Direct publish | Previous tag reference suffices |
| MINOR | Medium | Staged % where supported | Feature-flag check + revert path |
| MAJOR | High | Staged + extended monitoring | **Tested** rollback + data migration plan |

## Staged rollouts

- Chrome Web Store supports percentage rollout on updates
- AMO supports gradual rollout
- Use for MINOR/MAJOR; PATCH can go direct unless it touches core flows
- Rollback during staged rollout = halt rollout + submit fix — faster than full revert

## Release cadence

- Batch compatible changes into MINOR releases (each store submission costs review time)
- Avoid release-week pileups before holidays/store policy changes
- Never publish two versions in quick succession without monitoring the first

## Pre-release artifact preservation

- Tag the exact commit (`vX.Y.Z`) BEFORE submission
- Keep the exact packaged zip used for submission (stores don't guarantee byte-identical rebuilds)
- Changelog + release notes frozen at submission time — post-submit changes go in the NEXT version

## Store-side realities

- Review takes hours→days; a bad version can be live before review completes on fast-track updates
- Rejection ≠ rollback: fix and resubmit; the old version stays live
- Some stores allow unlisting/halt — know the mechanism before you need it
