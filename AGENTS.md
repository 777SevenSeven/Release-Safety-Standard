# Agent rules — Release Safety Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

This repo holds the **safety layers** of the delivery lifecycle. Build-quality skills (permissions, a11y, i18n, analytics instrumentation, audit gates, semver) live in [Browser-Extension-Engineering-Standard](https://github.com/777SevenSeven/Browser-Extension-Engineering-Standard).

## Layer order (binding)

```
git-workflow → feature-management → experimentation → [review gate] → release-management → disaster-recovery
```

- L1-L3 govern how work enters and is exposed
- The review gate (`/release-audit` in the Engineering Standard) sits between experimentation and release-management
- L4-L5 govern shipping and recovery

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

## Skill routing

- Branches, commits, PRs, merges, git recovery → `/git-workflow`
- Large feature, flag, isolation, feature removal → `/feature-management`
- Experiment, adoption metrics, "keep or kill?", post-release evaluation → `/experimentation`
- Release planning, freeze, staged rollout, "can we revert?", post-release monitoring → `/release-management`
- Release incident, corrupted data, lost artifacts, "how do we recover?" → `/disaster-recovery`
- Go/no-go gate, semver, changelog, store submission → sibling repo (`/release-audit`, `/versioning`)

## Cross-repo notes

- `/experimentation` consumes VVEs defined by `/product-analytics` (Engineering Standard)
- `/release-management` consumes `/release-audit` PASS + `/versioning` artifacts (Engineering Standard)
- When a skill here references a skill in the sibling repo, treat it as a dependency — check it exists before assuming coverage
