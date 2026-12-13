# Skill Dependencies — change surface → required checks

Map each changed surface to the checks it triggers. **Indirect dependencies count**: a UI change can implicate accessibility, QA evidence and docs even if one file was touched.

## Dependency table

| Change surface | Triggered checks |
|---|---|
| New button/flow in popup | code_review, accessibility, functional_qa, docs |
| New content-script behavior | code_review, functional_qa, cross_browser, regression |
| New system (analytics, sync, payments) | code_review, security_privacy, functional_qa, docs, regression |
| New public-facing page | seo, accessibility, functional_qa, readme/docs |
| New feature (any) | code_review, accessibility, security, functional_qa, docs |
| Permission or host-pattern change | security_privacy, cross_browser, docs, store_listing_review |
| Locale / i18n string changes | i18n, accessibility (RTL if ar), functional_qa spot-check |
| Storage schema / data migration | code_review, regression, rollback_plan (mandatory), disaster_recovery_review |
| Dependency / build-tool change | code_review, regression, security (supply chain), cross_browser smoke |
| Docs / README only | docs_review — everything else `NOT_APPLICABLE` |
| Store listing copy/assets only (no code) | store_listing_review — no release gates needed, but still needs human approval to submit |

## Cascade rules

- A `FAIL` fix that changes code re-triggers every check downstream of the changed surface.
- Version bump + changelog always required for a store publish (`/versioning`).
- Store-listing updates describing a *future* publish are drafts — they don't bypass the code gates for that publish.
- Changes touching `manifest.json` permissions/version re-trigger `permissions_security`, `cross_browser`, and `versioning` regardless of other surfaces.

## Minimal viable gate set

Even a tiny fix release requires at minimum: `code_review`, `functional_qa` (or justified N/A), `regression`, `cross_browser` smoke, `release_audit`, `versioning`, `rollback_plan` (PATCH may use the standard previous-tag revert path — still documented).
