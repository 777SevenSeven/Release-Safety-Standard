# Quality Gates — statuses, evidence, aggregation

## Status vocabulary

Every skill report uses exactly one of:

| Status | Meaning | Counts toward release? |
|---|---|---|
| `PASS` | Check executed, criteria met, evidence attached | Yes |
| `FAIL` | Check executed, problems found | No — blocks release |
| `BLOCKED` | Check could not execute (missing access, environment, dependency) | No — blocks release |
| `NOT_APPLICABLE` | Check doesn't apply to this change | Yes, only with written `reason` |
| `HUMAN_REVIEW` | Requires explicit human judgment (e.g. store-policy edge cases) | Blocks until human resolves |

Rules:

- `BLOCKED` is not `PASS`. A check that couldn't run is a risk, not a pass.
- `NOT_APPLICABLE` without `reason` is invalid — treat as `BLOCKED`.
- `FAIL` requires the findings; fix or get human waiver (documented in the release report).

## Evidence standard

A `PASS` is only valid with evidence: command run + result, test counts, audit score, file/line references, or store-console screenshot reference. "Looks fine" is not evidence.

## Aggregation

The release manifest (`templates/release-manifest.yaml`) lists every applicable check. Release is technically approved iff:

- every required check is `PASS` or justified `NOT_APPLICABLE`, and
- no check is `FAIL`, `BLOCKED`, or unresolved `HUMAN_REVIEW`, and
- the validated artifact hash matches the artifact to be submitted.

## Gate-to-skill mapping (typical)

| Gate | Skill(s) | Repo |
|---|---|---|
| code_review | `/code-quality` | Engineering |
| permissions_security | `/permission-governance` + security/privacy review | Engineering |
| i18n | `/i18n` | Engineering |
| accessibility | `/accessibility` | Engineering |
| seo | `/seo-in-code` | Engineering |
| analytics_privacy | `/product-analytics` | Engineering |
| functional_qa | testing skills + QA-repo evidence | Engineering + QA |
| regression | regression battery on package | Engineering + QA |
| cross_browser | `/cross-browser` (Chrome/Firefox/Edge load + smoke) | Engineering |
| engineering_audit | `/engineering-audit` | Engineering |
| release_audit | `/release-audit` | Engineering |
| versioning | `/versioning` | Engineering |
| git_safety | `/git-workflow`, `/feature-management` | Release-Safety |
| rollback | `/release-management` rollback plan | Release-Safety |
| store_listings | `/store-optimization`, `/store-creative-optimization` drafts | Growth |

A gate may be `NOT_APPLICABLE` — e.g. `seo` for an extension with no public page, `i18n` for a docs-only change.
