# Pull request policy

## PR template (minimum)

```markdown
## What & why
<change summary, linked issue/spec>

## Risk areas
<permissions, storage schema, APIs used, browser-specific behavior>

## Evidence
- [ ] Tests: <suite result>
- [ ] A11y: <if UI changed>
- [ ] i18n: <if strings changed — key coverage check>
- [ ] Permissions: <if manifest changed — matrix update>
- [ ] Cross-browser: <if APIs changed — which browsers tested>
- [ ] Analytics: <if events changed — schema + privacy check>

## Rollback notes
<how to revert this safely; data migration reversibility>

## Screenshots/recordings
<for UI changes>
```

## Rules

- No PR without evidence section filled — "tested locally" is not evidence
- UI changes need screenshots (before/after for redesigns)
- Manifest/permission changes call out store-review impact explicitly
- PRs stay small: >~500 lines changed → consider splitting
- Self-review before requesting review: re-read your own diff for secrets, debug code, unrelated changes
- Merge requires green checks; no admin-override merges without documented reason
