# Branch strategy

## Model

Trunk-based with short-lived branches — suits small extension projects:

```
main ──●──●──●──●──●──●──●──●──► (always releasable)
        \   / \   / \   /
         feat  fix  feat
```

- `main` = protected; every commit is a reviewed merge
- Feature branches live hours-to-days, not weeks
- Release branches only during freeze for high-risk releases

## Hotfix flow

```
main ──●──●──X(bad release live)
         \
          fix/critical-bug ──► PR ──► main ──► PATCH release
```

Hotfix branches from the RELEASED TAG if main has moved on with unrelated changes.

## Naming

- `feature/<slug>` — new functionality
- `fix/<slug>` — bug fix
- `chore/<slug>` — deps, tooling, CI
- `docs/<slug>` — documentation
- `release/vX.Y.Z` — freeze-period integration (optional)
- `revert/<slug>` — reverts

## Rules

- One concern per branch — a branch touching manifest + UI + analytics is three branches
- Rebase onto main frequently (or merge main in) to avoid drift — but never force-push shared branches
- Stale branch (>2 weeks) → split or abandon; don't let it rot
- Sub-branches allowed for decomposing large features (`feature/popup-redesign/a11y`) — merge order matters, document dependencies in PRs
