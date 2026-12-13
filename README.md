# Release Safety Standard

A modular system of Agent Skills for the **safety layer** of software delivery: git governance, feature lifecycle, experimentation, release management and disaster recovery — so every feature is measurable, every release is recoverable, and every change preserves the product's integrity.

Written for browser-extension workflows (references `chrome.storage`, store rollouts) but the practices are product-agnostic.

**Siblings:** [Browser-Extension-Engineering-Standard](https://github.com/777SevenSeven/Browser-Extension-Engineering-Standard) (build quality, permissions, analytics instrumentation, audit gates, semver) · [Browser-Extension-QA](https://github.com/777SevenSeven/Browser-Extension-QA) (behavioral validation + evidence that feeds `/release-audit`) · [Growth-Engineering-Standard](https://github.com/777SevenSeven/Growth-Engineering-Standard) · [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard)

## The layered pipeline

Skills execute as **sequential layers** — later layers assume earlier ones held:

```
L1 git-workflow          every change starts isolated on a branch
   │
L2 feature-management    features are isolated, flagged, deprecatable
   │
L3 experimentation       exposure happens only with hypothesis +
   │                      pre-defined keep/kill criteria + VVEs
   ▼
════ REVIEW & GATE ════  (lives in Engineering Standard:
   │                      testing → engineering-audit → release-audit)
   ▼
L4 release-management    freeze → staged rollout → monitored release
   │                      with documented rollback path
   ▼
L5 disaster-recovery     if anything breaks: escalate layers
                         flag → code → data → artifact
```

`/experimentation` also wraps the post-release measurement loop back into L2 decisions (promote / iterate / kill).

## Skills

| Layer | Skill | Role |
|---|---|---|
| L1 | `/git-workflow` | Protected `main`, feature branches, PR evidence policy, commit conventions, merge strategy, revert-over-reset |
| L2 | `/feature-management` | Feature isolation boundaries, extension-safe flags, staged exposure, deprecation flow |
| L3 | `/experimentation` | Falsifiable hypotheses, VVE-based measurement, pre-defined rollback criteria, experiment log |
| L4 | `/release-management` | Release strategy per bump, release freeze, 3-level rollback, post-release monitoring |
| L5 | `/disaster-recovery` | Incident response: 4 recovery layers, scenario playbooks, backup validation drills |

## Cross-repo dependencies

| Need | Provided by |
|---|---|
| VVEs / event instrumentation | Browser-Extension-Engineering-Standard `/product-analytics` |
| Go/no-go gate (17 checks) | `/release-audit` |
| Semver mechanics, changelog | `/versioning` |
| Testing evidence | `/testing` |

## Non-negotiable rules

1. **Never commit to `main` directly** for features/fixes.
2. **Never overwrite the only recoverable version** — tags and artifacts are permanent.
3. **`git revert` > `git reset`** on shared/published history; never force-push shared branches.
4. **Every MINOR/MAJOR or data-migration release has a rollback plan** — tested for high-risk releases.
5. **Store rollback ≠ git rollback** — plan the store-side path explicitly.
6. **Experiments define kill criteria before exposure** — no moving goalposts.
7. **Feature flags never hide anything from store reviewers** and never disable core functions remotely.
8. **Recovery restores behavior, not just code** — user data and orphaned injections count.
9. **Humans approve** releases, kills, and exceptions — the agent recommends with evidence.

## Status

v0.1 — extracted from Browser-Extension-Engineering-Standard v0.3 as the dedicated safety layer.
