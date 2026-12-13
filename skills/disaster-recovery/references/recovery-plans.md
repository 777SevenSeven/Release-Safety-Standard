# Recovery playbooks

Scenario → layer → steps. Adapt per product; keep entries tested.

## Bad feature release (feature broken, rest fine)

1. Flag off the feature (Layer 1) — verify inert
2. If no flag: `git revert` feature commits → hotfix PATCH (Level 2)
3. Deprecation flow if feature is being killed permanently

## Bad release (multiple features, core degraded)

1. Halt staged rollout immediately
2. Build recovery version from last stable tag + forward-port any safe fixes
3. Submit as NEW version (version numbers only increase)
4. Monitor: error rate, VVEs vs. bad-version baseline

## Data migration gone wrong

1. Ship recovery build reading BOTH schemas
2. Auto-migrate-back or provide reset path
3. Communicate to affected users (options-page notice + store listing note if severe)

## Store rejection of current live version's update

- Old version stays live — not an incident unless the rejection was of a SECURITY fix; then expedite resubmission

## Compromised dependency / security incident

1. Pin/replace dependency immediately
2. If exploitable: expedited PATCH + consider store unlist request
3. Rotate any exposed credentials; audit what data was reachable
4. Incident report + skill update

## Repo/remote loss

1. Clone from any local mirror; if none, reconstruct from latest tag + reflog
2. **Prevention**: ensure ≥2 clones exist (CI mirror counts); document in repo README

## Orphaned content scripts after rollback

Old injected code persists on open tabs until reload. Mitigations: recovery build detects version mismatch and self-disables, or communicate "reload your tabs" in popup/store notes.
