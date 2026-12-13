# Release Checklist — executable verification

Run top to bottom once per release candidate. Each item maps to a manifest check.

## Pre-flight

- [ ] Change set inventoried; surface tags assigned
- [ ] Applicable checks listed in `release-manifest.yaml` (no silent skips)
- [ ] Branch merged to release line per `/git-workflow`; baseline tag identified

## Gates (all must be PASS or justified NOT_APPLICABLE)

- [ ] code_review — `/code-quality` evidence attached
- [ ] permissions_security — permission diffs reviewed, privacy reviewed
- [ ] i18n — locales complete for shipped strings; package `_locales/` covers intended store markets (or N/A)
- [ ] accessibility — popup/pages audited (or N/A)
- [ ] seo — public surfaces checked (or N/A)
- [ ] analytics_privacy — instrumentation matches docs, zero-telemetry claims verified (or N/A)
- [ ] functional_qa — behavior verified with evidence
- [ ] regression — battery green **on the package**
- [ ] cross_browser — Chrome + Firefox + Edge load/smoke results
- [ ] engineering_audit — score recorded
- [ ] release_audit — PASS (Engineering Standard, 17 checks)
- [ ] versioning — semver bump, changelog, tag done
- [ ] git_safety — branch/PR/merge rules followed
- [ ] rollback_plan — documented; tested if MINOR/MAJOR/data-migration
- [ ] store_listings — drafts ready (descriptions, screenshots, search terms); listing locales verified against package `_locales/` — submission still gated

## Artifact integrity

- [ ] Package built from validated source
- [ ] Package tested after build (load/install the artifact itself)
- [ ] SHA-256 recorded in manifest
- [ ] **Freeze declared** — no further source/artifact changes

## Authorization & publish

- [ ] `release-report.md` generated and presented
- [ ] **Explicit human authorization received** (verbatim approval, not assumed)
- [ ] Store submissions executed only for authorized targets
- [ ] Submission IDs + timestamps recorded
- [ ] Post-release smoke check on live version scheduled/per `release-management`

## Abort conditions — stop and report instead of proceeding

- Any required check is `FAIL` or `BLOCKED`
- Artifact hash differs from validated hash
- Human approval is ambiguous or missing
- Store review demands changes that alter the validated artifact
