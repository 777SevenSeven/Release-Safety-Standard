# Release validation — beyond the gate

`/release-audit` decides go/no-go. This checklist covers the mechanics around it.

## Before freeze

- [ ] All in-flight branches merged or explicitly deferred
- [ ] `/engineering-audit` baseline current
- [ ] Known issues documented (won't-fix items stated, not hidden)

## During freeze

- [ ] Only fix commits merge — each justified in PR/commit message
- [ ] No version-string edits except the release commit itself
- [ ] Candidate build produced and smoke-tested unpacked in all 3 browsers

## At submission

- [ ] Tag created on exact submitted commit
- [ ] Packaged artifact preserved (zip per store if formats differ)
- [ ] Store listing fields updated (version-specific "what's new")
- [ ] Privacy disclosures match actual data collection
- [ ] Permission justifications current (stores re-prompt on new permissions)

## After publish

- [ ] Store review status tracked to resolution
- [ ] Post-publish smoke test on the LIVE store version (not just unpacked)
- [ ] Metrics baseline recorded for rollback comparison
- [ ] Rollback plan armed — previous stable tag identified

## Incident path

If anything fails post-publish: `/disaster-recovery` + `references/rollback-procedures.md` Level 1→3 escalation.
