---
name: experimentation
description: Validate features with evidence before and after release — hypothesis definition, adoption measurement via VVEs, regression detection, and explicit rollback criteria. Use when shipping experimental features, evaluating a new version's reception, or deciding whether to keep, iterate, or revert a feature. Prevents both premature kills (low usage ≠ dissatisfaction) and zombie features (kept forever because nobody measured).
---

# Experimentation & Feature Validation

> Skills referenced as `/product-analytics`, `/release-audit`, `/versioning`, `/testing`, `/engineering-audit` live in the sibling repo **Browser-Extension-Engineering-Standard**.

## Objective

Feature decisions are evidence-based: defined hypothesis → instrumented measurement → explicit keep/iterate/kill criteria — with rollback readiness if the data turns bad.

## When to use

- Shipping an experimental/flagged feature
- Evaluating reception after a MINOR/MAJOR release
- "Should we keep this feature?" questions
- Post-release metric review (feeds `/release-management` rollback decisions)

## When not to use

- Core function validation (that's just `/testing`)
- One-off bug fixes (no experiment needed)

## Workflow

### 1. Hypothesis before exposure

Every experiment starts with a falsifiable statement:

> "Users who see <feature> will <behavior> at ≥ <rate> vs. control, without increasing <negative metric>."

Example: "Users with the new popup will complete the enable-flow ≥85% as often as the old popup, with no increase in disable-rate."

If you can't state the hypothesis, it's not an experiment — it's a guess. See `references/hypothesis-validation.md`.

### 2. Instrument before exposing

VVEs and guardrail metrics must exist BEFORE the flag rolls out (`/product-analytics`). No instrumentation → no experiment → don't ship flagged.

### 3. Define decision criteria upfront

Write down BEFORE looking at data:

- **Keep threshold**: metric ≥ X for N days/users
- **Iterate trigger**: metric between X and Y → investigate specific friction
- **Kill/rollback trigger**: metric < Z OR guardrail breached (errors up, retention down, core-feature VVEs down)
- Minimum sample size — don't decide on 12 users

See `references/rollback-criteria.md`.

### 4. Measure

Compare against baseline (previous version's metrics), not against zero. Account for: sample size, period, locale mix, external factors (store featuring, seasonal usage). See `references/adoption-measurement.md`.

### 5. Decide

| Outcome | Action |
|---|---|
| Keep criteria met | Promote: remove flag, document result |
| Iterate trigger | Diagnose friction, ship fix, extend window |
| Kill/rollback trigger | Flag off → deprecation flow (`/feature-management`) or version rollback (`/release-management`) |

### 6. Record

Experiment log: hypothesis, window, sample, metrics, decision, outcome. Failed experiments are data — they feed skill improvements and future hypotheses.

## Rules

- **Low usage ≠ dissatisfaction**: a feature serving a niche segment can have low adoption and high value-per-user — check VVE depth, not just reach
- **No peeking-and-deciding**: criteria set before data collection; changing thresholds mid-experiment invalidates it
- Guardrail metrics are as important as success metrics — a feature that lifts its own usage while hurting core VVEs is a failure
- External confounders get noted: a store feature, a viral mention, or a competitor's outage can move metrics — don't attribute causation without controls
- Decisions cite numbers with source labels (`[verified]`/`[store-reported]`/`[estimate]`)

## Validation

- Hypothesis + criteria documented before exposure
- VVEs + guardrails instrumented and verified firing
- Decision cites metric values, sample size, and window
- Kill decisions executed via flag/deprecation — not silent code deletion

## References

- `references/hypothesis-validation.md` — writing falsifiable hypotheses
- `references/adoption-measurement.md` — metrics, baselines, confounders
- `references/rollback-criteria.md` — pre-defined kill/keep thresholds
