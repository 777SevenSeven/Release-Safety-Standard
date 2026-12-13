# Contributing — Release Safety Standard

Same evolution model as the sibling standards: skills improve through real incidents and near-misses.

## How skills improve

1. **Trigger**: a real release incident, rollback, experiment decision, or git accident reveals a gap.
2. **Proposal**: document what happened — timeline, decision point, what the skill missed.
3. **Update**: add the lesson to the relevant skill or reference file.
4. **Validation**: check against at least one real scenario before it becomes standard.

## Rules for skill changes

- `SKILL.md` stays concise — depth goes in `references/`
- Frontmatter `description` must say when to use the skill (routing depends on it)
- Preserve the layer model — a skill's position in L1-L5 is part of its contract; moving layers requires updating `AGENTS.md` and `README.md`
- Rules that gate releases or block work must cite their evidence requirement
- Update routing tables when adding/removing skills

## Repo layout

```
skills/<name>/SKILL.md     — agent-facing definition (+ references/)
templates/                 — rollback-plan and other operational templates
```
