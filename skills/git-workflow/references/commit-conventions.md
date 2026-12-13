# Commit conventions

## Format

```
<type>(<scope>): <imperative summary ≤72 chars>

<body — why, not what; link issue/spec>
```

## Types

| Type | Use |
|---|---|
| `feat` | New feature/behavior |
| `fix` | Bug fix |
| `refactor` | Behavior-preserving restructure |
| `perf` | Performance improvement |
| `a11y` | Accessibility fix/feature |
| `i18n` | Locale/string changes |
| `sec` | Security fix |
| `chore` | Tooling, deps, CI, repo hygiene |
| `docs` | Documentation only |
| `test` | Test-only changes |
| `revert` | Reverts a previous commit |

## Scopes (examples)

`manifest`, `popup`, `background`, `content-script`, `i18n`, `analytics`, `permissions`, `icons`, `docs`, `release`

## Rules

- Imperative mood: "add", "fix", "remove" — not "added"/"fixes"
- One logical change per commit — don't bundle unrelated edits
- Never commit: secrets, `.env`, build output, `node_modules`, OS junk (`Thumbs.db`, `.DS_Store`)
- Version-bump commits are their own commit: `chore(release): vX.Y.Z`
- Merge commits and tag messages follow the same style
