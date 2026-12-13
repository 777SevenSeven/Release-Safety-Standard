# Release Workflow — gate order and dependencies

The canonical sequence for taking a change set to store publication. Steps may be skipped only when marked `NOT_APPLICABLE` with justification in the skill report.

## Phase A — Intake & planning

1. **Change inventory** — enumerate what changed: `git diff` against last release tag, PR contents, session work log.
2. **Surface classification** — tag each change: `ui`, `logic`, `permissions`, `storage`, `i18n`, `public-page`, `analytics`, `docs-only`, `deps`.
3. **Applicability mapping** — run `skill-dependencies.md` against the surface tags → required check list.

## Phase B — Development-time gates (parallelizable where independent)

Order within this phase follows the Engineering Standard execution hierarchy:

```
code-quality → permission-governance → i18n → accessibility → security
→ cross-browser → seo-in-code → product-analytics → testing
→ engineering-audit → release-audit → versioning
```

- `security` = permission/host-pattern review + privacy review of analytics/data handling
- `testing` includes regression battery; QA-repo evidence (manual/exploratory) attaches here for user-facing changes
- `release-audit` is the Engineering go/no-go; its FAIL blocks everything downstream
- `versioning` produces the version bump + changelog + tag — **before** the package is built

Phase B outputs: one `skill-report.yaml` per executed skill.

## Phase C — Release candidate

1. Build the store package from the bumped source.
2. Run the validation battery **on the package** (load unpacked / install the zip in each target browser).
3. SHA-256 the package artifact; record in `release-manifest.yaml`.
4. Freeze: no source changes from this point. Any change → back to the affected Phase B steps.

## Phase D — Gate evaluation

- Aggregate all skill reports into the manifest.
- `FAIL`/`BLOCKED` on any required check → return to Phase B for that check; cascade invalidation to Phase C if code changed.
- All green → technically approved. Proceed to Phase E.

## Phase E — Human authorization (hard stop)

- Generate `release-report.md` from the manifest.
- Present to the human: version, per-gate status, artifact hash, rollback plan, store targets, listing status.
- **Wait.** Do not submit, upload, or publish anything.

## Phase F — Publish (only after authorization)

1. Submit package + listings to each authorized store (CWS, Edge Partner Center, AMO).
2. Record submission IDs/timestamps in the manifest.
3. Post-release: monitor per `/release-management` triggers; verify live version matches the validated artifact hash/version.

## Failure handling

- A fix during Phase B/C/D invalidates every downstream check whose inputs changed. When in doubt, re-run.
- A failed store review after publish is a `/release-management` + `/disaster-recovery` concern, not a governance re-run — but the post-mortem feeds back into skill improvements.
