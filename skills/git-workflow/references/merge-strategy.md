# Merge strategy

## Decision table

| Situation | Strategy | Why |
|---|---|---|
| Feature branch, few commits | **Squash** | Clean main history; PR becomes one logical commit |
| Feature branch, meaningful commit sequence | **Merge commit** (`--no-ff`) | Preserves development history for archaeology |
| Hotfix | **Squash or merge commit** — either fine | Speed matters; keep it simple |
| Cleaning your own unpushed branch | **Rebase** onto main | Linear history before PR |
| Published/shared commits | **Never rebase** | Use revert instead |

## Rules

- `main` should be bisectable — avoid merge bubbles that hide what changed
- After squash-merge, delete the branch — the PR retains context
- Merge commits get descriptive messages: `Merge feature/popup-redesign: accessible popup UI`
- Conflicts resolved by understanding both sides — never `--ours`/`--theirs` wholesale on shared code without review
- If a merge goes wrong post-push: `git revert -m 1 <merge>` — don't reset main
