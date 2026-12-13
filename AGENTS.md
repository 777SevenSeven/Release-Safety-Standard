# Agent rules — Release Safety Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

## Checklist chain (mandatory handoff)

Work in this repo follows `CHECKLIST.md` at the repo root — run it top to bottom for delivery-safety tasks. **When the checklist completes, continue to the next repo's checklist** — the chain is:

`Growth → Browser-Extension-Engineering → Browser-Extension-QA → Release-Safety → README-Engineering → (loop to Growth)`

Do not stop at this repo's boundary if the user's goal spans the full product lifecycle — the checklist's Handoff section names the next repo. Each repo's checklist prescribes its own verification standards; finishing one without starting the next is an incomplete task unless the user scoped the work to this repo only.

This repo holds the **safety layers** of the delivery lifecycle. Build-quality skills (permissions, a11y, i18n, analytics instrumentation, audit gates, semver) live in [Browser-Extension-Engineering-Standard](https://github.com/777SevenSeven/Browser-Extension-Engineering-Standard).

## Layer order (binding)

```
git-workflow → feature-management → experimentation → [review gate] → release-management → disaster-recovery
```

- L1-L3 govern how work enters and is exposed
- The review gate (`/release-audit` in the Engineering Standard) sits between experimentation and release-management
- L4-L5 govern shipping and recovery
- `/release-governance` sits **above** all layers for anything headed to a store: it decides which skills apply, aggregates their evidence, and owns the publish/no-publish decision. No skill publishes on its own initiative.

## Mandatory rules

- Never commit to `main` for features/fixes — branch first
- Never overwrite the only working version; preserve tags + submission artifacts
- `git revert` preferred on shared history; `reset` only on local unpushed work
- No force-push or tag deletion on shared/published state without explicit human authorization
- Experimental features require: hypothesis + VVEs + pre-defined keep/kill criteria BEFORE exposure
- Feature flags: offline-safe, privacy-safe, never hide permissions/features from store reviewers, never remote-kill core functions
- MINOR/MAJOR or data-migration releases require a documented rollback plan; high-risk releases require a tested one
- Store rollback ≠ git rollback — always plan the store-side path
- Recovery restores product behavior including user data — not just old code
- Kill/promote/exception decisions need human approval; agent provides evidence
- **No skill publishes to stores (CWS/Edge/AMO) on its own initiative** — publication only via `/release-governance` after all applicable gates pass and explicit human authorization (`policies/no-premature-publishing.md`)
- **The submitted artifact must be the validated artifact** — SHA-256 recorded, no post-validation changes (`policies/artifact-integrity.md`)
- **Technical approval ≠ publish authorization** — always present the release report and wait (`policies/human-approval.md`)

## Skill routing

- Anything headed to a store: listing update, package upload, version publish, "is this ready to ship?" → `/release-governance` FIRST — it determines which other skills apply and owns the go/no-go
- Branches, commits, PRs, merges, git recovery → `/git-workflow`
- Large feature, flag, isolation, feature removal → `/feature-management`
- Experiment, adoption metrics, "keep or kill?", post-release evaluation → `/experimentation`
- Release planning, freeze, staged rollout, "can we revert?", post-release monitoring → `/release-management`
- Release incident, corrupted data, lost artifacts, "how do we recover?" → `/disaster-recovery`
- Go/no-go gate, semver, changelog, store submission → sibling repo (`/release-audit`, `/versioning`)
- Store listing drafts/copy → Growth-Engineering-Standard (`/store-optimization`, `/distribution-automation`) — drafts allowed pre-gate, submission gated by `/release-governance`

## Cross-repo notes

- `/experimentation` consumes VVEs defined by `/product-analytics` (Engineering Standard)
- `/release-management` consumes `/release-audit` PASS + `/versioning` artifacts (Engineering Standard)
- When a skill here references a skill in the sibling repo, treat it as a dependency — check it exists before assuming coverage
