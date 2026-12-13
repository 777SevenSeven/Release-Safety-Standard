# Feature deprecation

Removing a feature is a product decision, not a cleanup. Follow the flow:

## 1. Decision

Evidence from `/experimentation`: sustained low value, negative metrics, maintenance cost exceeds value, or strategic replacement.

## 2. Notice period

- In-product deprecation notice (i18n'd) for user-facing features — minimum one MINOR release cycle
- Docs/changelog announcement
- Migration path for user data: export, auto-migrate to replacement, or explicit deletion with consent

## 3. Flag default flip

- Flag off by default in next MINOR; remove flag + code in following MINOR (two-release minimum for experimental features)
- Core-adjacent features may need MAJOR + longer notice

## 4. Removal checklist

- [ ] Flag + code removed
- [ ] `feature_<name>_*` storage keys migrated or cleaned (with consent where user data)
- [ ] i18n keys removed from ALL locales (keep key parity — `/i18n`)
- [ ] Analytics events for the feature marked deprecated in taxonomy (stop emitting; keep historical data readable)
- [ ] Docs/README updated
- [ ] Changelog entry under `Removed`/`Deprecated`
- [ ] Store "what's new" mentions removal if user-visible

## 5. Post-removal

- Monitor error reports for orphaned references (content scripts on old pages, stale storage)
- Keep the removal commit revertable for one release cycle
