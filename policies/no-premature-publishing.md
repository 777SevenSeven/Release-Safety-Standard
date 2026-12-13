# Policy — No Premature Publishing

**Rule:** No store listing update, package upload, version submission, or publication happens before every applicable skill gate has reached `PASS` (or justified `NOT_APPLICABLE`).

## What counts as "publishing"

- Clicking "Submit for review" / "Publish" in Chrome Web Store, Edge Partner Center, or Firefox AMO
- Uploading a new package version to any store
- Changing live listing fields that take effect on the currently-published version
- Announcing/releasing a version externally

## What does NOT count as publishing (allowed earlier)

- Saving **drafts** in store dashboards (descriptions, screenshots, search terms)
- Preparing listing copy and creatives (Growth skills)
- Version bump in source code, changelog, git tag
- Building and locally validating the release package

## Why

Listings and packages describe the *next* publish. If code changes after listing prep — or worse, if listing work happens while code gates are still failing — the store ends up advertising or shipping an unvalidated artifact. Drafts are cheap; submissions are gated.

## Violation response

If a submission occurred before gates passed: stop, document what was submitted vs. what was validated, and either complete the missing gates immediately or withdraw/revert the submission per store policy. Report the gap in the release report.
