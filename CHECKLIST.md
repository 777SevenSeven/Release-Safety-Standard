# Checklist — Release Safety Standard

Agent checklist for safe delivery: how changes get branched, exposed, shipped and recovered.

**Prerequisites:** Browser-Extension-Engineering-Standard checklist items relevant to the change are done (tests green, audit current), and Browser-Extension-QA has produced evidence for user-facing behavior changes.
**Next repo:** README-Engineering-Standard (presentation) → then loop back to Growth-Engineering-Standard for the next measurement cycle.

## G0 — release-governance (required for anything headed to a store)

- [ ] Applicable skills determined via `skills/release-governance/references/skill-dependencies.md` — no silent skips
- [ ] Each applicable check delivered a `skill-report` (PASS/FAIL/BLOCKED/NOT_APPLICABLE+reason/HUMAN_REVIEW)
- [ ] `release-manifest.yaml` aggregates all checks; any FAIL/BLOCKED stops the release
- [ ] Package built, tested as artifact, SHA-256 recorded, freeze declared
- [ ] `release-report.md` presented; **explicit human authorization received** before any store submission
- [ ] Policies honored: `policies/no-premature-publishing.md`, `policies/artifact-integrity.md`, `policies/human-approval.md`

## L1 — git-workflow

- [ ] Work on a branch (`feature/`, `fix/`, `chore/`) — never direct to `main`
- [ ] PR has evidence section filled (tests, a11y/i18n/permissions/cross-browser/analytics as applicable)
- [ ] Merge strategy chosen per `references/merge-strategy.md`; branch deleted after merge

## L2 — feature-management

- [ ] Significant features isolated (module boundary, namespaced storage/messages/i18n)
- [ ] Experimental features have flags with documented default + removal date
- [ ] Feature being removed → deprecation flow (notice → flag off → removal), not silent deletion

## L3 — experimentation

- [ ] Flagged/experimental features have: hypothesis + VVEs + pre-defined keep/iterate/kill criteria documented BEFORE exposure
- [ ] Guardrail metrics defined (core VVE, error rate, retention proxy)
- [ ] Post-exposure: metrics compared vs. baseline; decision recorded in experiment log

## L4 — release-management

- [ ] Release classified (PATCH/MINOR/MAJOR) with justification
- [ ] `/release-audit` (Engineering Standard) PASS or conditions documented
- [ ] Release freeze honored if in freeze window
- [ ] Rollback plan exists for MINOR/MAJOR/data-migration (`templates/rollback-plan.md`); tested for high-risk
- [ ] Staged rollout considered; monitoring triggers defined BEFORE publish
- [ ] Post-release: metrics vs. baseline checked; incident path known

## L5 — disaster-recovery (during incidents or pre-high-risk drills)

- [ ] Recovery layer chosen (flag → code → data → artifact)
- [ ] User data preservation verified for the scenario
- [ ] Post-incident: timeline + root cause + skill/plan update recorded

## Handoff

✅ This repo's checklist complete.

**Continue to:** [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard)
— present the work: README/docs reflect changes, badges, verified impact metrics.
Then loop back to [Growth-Engineering-Standard/CHECKLIST.md](https://github.com/777SevenSeven/Growth-Engineering-Standard/blob/main/CHECKLIST.md) for the next measurement cycle.
