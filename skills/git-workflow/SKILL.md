---
name: git-workflow
description: Enforce safe git practices for extension repos — protected main, feature branches for significant work, PR policy, commit conventions, merge strategy, revert-over-reset rules. Use when creating branches, writing commits/PRs, merging, or recovering from mistakes. Prevents the "only working version overwritten" failure mode.
---

# Git Workflow & Branch Governance

> Skills referenced as `/product-analytics`, `/release-audit`, `/versioning`, `/testing`, `/engineering-audit` live in the sibling repo **Browser-Extension-Engineering-Standard**.

## Objective

No significant change lands unreviewed on `main`; every change is recoverable; history stays honest.

## When to use

- Starting any non-trivial feature/fix
- Writing commits or PRs
- Merging work
- Recovering from a bad commit/merge

## When not to use

- Reading code, docs-only typo fixes on a branch you're already on (still: never commit straight to `main` for anything beyond trivial)

## Binding rules

1. **Never commit directly to `main`** for features or fixes — branch first
2. **Never overwrite the only working version** — stable baseline always exists (last tag/release)
3. **`git revert` > `git reset`** on shared/published history; `reset` only on local unpushed work
4. **Never force-push** shared branches or delete published tags — explicit human authorization required
5. **Large features get their own branch** — and can be split further (`feature/popup-redesign/layout`, `/a11y`, `/i18n`); don't over-nest

## Workflow

### 1. Branch

```
main (protected, always releasable)
 ├── feature/<name>        # significant features
 ├── fix/<name>            # bug fixes
 ├── chore/<name>          # tooling, deps, docs
 └── release/vX.Y.Z        # optional release-prep branch during freeze
```

Branch from latest `main` (or last stable tag for hotfixes). Keep branches short-lived.

### 2. Develop in isolation

Scope the branch to one concern. Unrelated changes → separate branches. See `/feature-management` for flag-gated work.

### 3. Test before PR

`/testing` + relevant skill checks (a11y for UI, `/permission-governance` for manifest, `/cross-browser` for API changes). PR describes evidence, not intentions.

### 4. PR & review

PR includes: what/why, risk areas, test evidence, rollback notes for risky changes. Merge only after review/CI green.

### 5. Merge strategy

- **Squash** for feature branches (clean main history)
- **Merge commit** when branch history matters (large multi-commit features)
- **Rebase** only for cleaning YOUR unpushed branch — never rebase shared/published commits
- Delete merged branches; keep tags forever

### 6. Recovery paths

| Situation | Action |
|---|---|
| Bad commit on feature branch | `git revert` or amend if unpushed |
| Bad merge on main | `git revert -m 1 <merge-sha>` |
| Published release broken | `/release-management` rollback procedures |
| Lost work | reflog → recovery branch; never `reset --hard` on shared state |

## Rules

- Commit messages: imperative, scoped (`fix(popup): ...`, `feat(analytics): ...`) — see `references/commit-conventions.md`
- No `--no-verify`, no skipped hooks without documented reason
- Secrets never committed (use env/secrets management)
- Binary artifacts (zips, screenshots) only when they ARE the deliverable — build output stays out

## Validation

- `main` history shows only reviewed merges
- Every release tag points to a commit that passed `/release-audit`
- No force-push events on shared branches (check `git log`/`reflog` if suspicious)

## References

- `references/branch-strategy.md` — naming, lifecycle, hotfix flow
- `references/pull-request-policy.md` — PR template & evidence requirements
- `references/commit-conventions.md` — message format
- `references/merge-strategy.md` — squash vs merge vs rebase decision table
