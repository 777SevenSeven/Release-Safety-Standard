---
name: release-governance
description: Central orchestration layer that decides which skills must run for a change, in what order, and whether a release may proceed to store submission. Use BEFORE any store listing update, package upload, or version publish. Enforces the four inviolable rules — no publishing before applicable skills complete, no approval without evidence, no artifact changes after final validation, no store publication without explicit human authorization. Use when asked "can we ship this?", "update the store listing", "prepare a release", or whenever a change is ready for stores.
---

# Release Governance

> Skills referenced as `/release-audit`, `/versioning`, `/testing`, `/engineering-audit`, `/product-analytics`, `/i18n`, `/accessibility`, `/permission-governance`, `/cross-browser`, `/code-quality` live in the sibling repo **Browser-Extension-Engineering-Standard**. QA evidence comes from **Browser-Extension-QA**. Growth/store-listing work comes from **Growth-Engineering-Standard** (`/store-optimization`, `/distribution-automation`, `/store-reviews`).

## Objective

No version reaches a store before every applicable development, review, test, documentation and validation step has passed — and the exact artifact that passed validation is the exact artifact submitted. Skills prepare and validate; **only this process, with explicit human authorization, publishes**.

## The problem this solves

Skills treat implementation, validation, documentation and publication as independent activities. The result: store listings get updated for code that hasn't shipped, packages get regenerated after tests ran, and "done" gets claimed without evidence. Release Governance makes publication a **gated consequence** of evidence, not a parallel activity.

## The four inviolable rules

1. **No publishing before applicable skills complete** — a store listing, package upload, or version release happens only after all triggered checks reach PASS / justified NOT APPLICABLE.
2. **No approval without evidence** — every check delivers a status + evidence. `BLOCKED` never counts as `PASS`. `NOT APPLICABLE` requires a written justification.
3. **No artifact changes after final validation** — the package submitted to stores must be bit-identical to the package that passed validation. Any change invalidates affected approvals and repeats the checks.
4. **No store publication without explicit human authorization** — technical approval ≠ publish authorization. Even with all gates green, present the release report and wait for the human to authorize submission.

See `policies/no-premature-publishing.md`, `policies/artifact-integrity.md`, `policies/human-approval.md`.

## Hierarchy

- **Level 1 — Orchestration (this skill):** decides which skills participate, in what order, and whether gates are met. Owns the release manifest and the final go/no-go.
- **Level 2 — Specialized skills:** `/code-quality`, `/permission-governance`, `/i18n`, `/accessibility`, `/cross-browser`, `/seo-in-code`, `/product-analytics`, `/testing`, `/engineering-audit`, `/release-audit`, `/versioning` (Engineering Standard); QA evidence skills (Browser-Extension-QA); `/git-workflow`, `/feature-management`, `/release-management`, `/disaster-recovery` (this repo). Each executes its responsibility and delivers a standardized report.
- **Level 3 — Release execution:** package build → artifact hashing → store submission prep → human authorization → publish → post-release verification. Executed under this skill's control, never by an individual skill.

## Boundary

- `/release-management` — rollback plans, freeze windows, staged rollout, post-release monitoring. Governance **consumes** its rollback plan as a gate input; it does not replace it.
- `/release-audit` — the 17-check go/no-go inside Engineering Standard. Governance treats its result as one check among the applicable set.
- `/versioning` — semver mechanics (manifest bump, changelog, tag). Version bump happens **before** final validation; the validated artifact is what gets published.
- This skill — orchestration, applicability decisions, evidence aggregation, publish authorization.

## When to use

- Any request to update a store listing, upload a package, or publish a version
- "Is this ready to ship?" / "prepare a release"
- After a batch of changes across multiple skills, before handoff to stores

## When not to use

- Single-skill tasks with no release intent (e.g. "fix this function") → route directly to that skill
- Post-release incident → `/disaster-recovery`
- Pure git mechanics → `/git-workflow`

## Workflow

### 1. Intake — what changed?

Collect the change set (branch diff, PR description, session history). Identify touched surfaces: popup UI, content scripts, permissions, storage schema, locales, public pages, analytics.

### 2. Applicability — which skills are triggered?

Map the change set through `references/skill-dependencies.md`. Output: a list of required checks. **Indirect dependencies count** — a popup button change triggers accessibility + QA + docs even if only one file was edited. A permission change triggers security + cross-browser + documentation.

Not every change needs every skill — a docs-only edit may make accessibility `NOT APPLICABLE`. But no *required* check may be skipped silently.

### 3. Execute gates in dependency order

Follow `references/release-workflow.md`. Each skill produces a `skill-report` (`templates/skill-report.yaml`) with status + evidence. Aggregate into the release manifest (`templates/release-manifest.yaml`).

Statuses: `PASS` | `FAIL` | `BLOCKED` | `NOT_APPLICABLE` (justification required) | `HUMAN_REVIEW`.

### 4. Build the release candidate

- Apply version bump (`/versioning`) — manifest version is part of the code, bumped **before** final validation
- Generate the store package (zip for CWS/AMO, package for Edge)
- Run the full test battery **against the packaged artifact**, not just source
- Record SHA-256 of the package (`policies/artifact-integrity.md`)

### 5. Gate evaluation

- Any `FAIL` or `BLOCKED` → fix and repeat affected steps. A fix that touches code invalidates downstream checks.
- All applicable checks `PASS`/`NOT_APPLICABLE` → release candidate is technically approved.

### 6. Human authorization — mandatory pause

Present `templates/release-report.md` to the user: version, gate results, artifact hash, rollback plan reference, store targets. **Stop and wait.** Publication only proceeds on explicit approval.

### 7. Publish + verify

Only after authorization: submit package to stores (Chrome Web Store, Edge Partner Center, Firefox AMO as applicable), update listings via Growth skills' outputs, then post-release verification per `references/release-checklist.md`.

## Activity timing (binding distinction)

| Activity | When |
|---|---|
| Version bump in code (manifest) | Before final validation |
| Generate release package | After implementation, before final validation |
| Test the package itself | After package generation, before approval |
| Prepare store descriptions/screenshots | May happen early (Growth skills) — listings are drafts until publish |
| Submit package to stores | After ALL gates pass |
| Publish/release update | After explicit human authorization |

Testing code and then modifying it to produce the published version — without retesting — is a violation of rule 3.

## Evidence requirements

- Every `PASS` cites what was run (command, test suite, audit output)
- Every `NOT_APPLICABLE` cites why the check doesn't apply to this change
- The release report lists the artifact SHA-256 that was validated
- Store-listing drafts (descriptions, screenshots) are allowed pre-gate; **submitting** them is not

## Anti-patterns

- Updating a store listing "while waiting for review" of unrelated code — listings describe the *next* publish, and that publish needs its own gate run
- Regenerating the package after tests passed (hash changes → revalidate)
- Treating "tests passed on source" as "package validated"
- Letting a specialized skill decide to publish because "everything looks fine"
- `NOT_APPLICABLE` without a reason; `BLOCKED` reported as `PASS`
