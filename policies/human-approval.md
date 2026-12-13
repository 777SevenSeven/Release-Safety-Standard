# Policy — Human Approval

**Rule:** Technical approval is not publication authorization. Even with every gate green, the agent presents the release report and waits for explicit human approval before any store submission.

## What the agent must present

- Version + target stores
- Per-gate status table (PASS / FAIL / BLOCKED / NOT_APPLICABLE + evidence summary)
- Artifact SHA-256 being submitted
- Rollback plan reference
- Known risks / waivers
- Listing draft status (what's staged vs. what ships)

## What counts as authorization

- An explicit statement approving the release ("pode publicar", "submit it", "approved")
- Scoped: approval for specific stores/versions only covers those targets

## What does NOT count

- Silence, "ok", or approval of an earlier step
- Approval given before the release report was presented
- Approval inferred from "tests passed"

## Revocation

Authorization covers the exact artifact hash and version presented. If the artifact changes after approval, the approval is void — re-validate and re-request.
