# Rollback criteria — define before you ship

Write these into the experiment doc BEFORE exposure. Numbers are examples — set real thresholds per product.

## Keep criteria (ALL must hold at decision point)

- Feature VVE rate ≥ target (e.g., ≥80% of attempts succeed)
- Adoption ≥ minimum (e.g., ≥10% of eligible users try it, or documented niche justification)
- Guardrails unbreached: core VVE rate within ±5% of baseline; error rate ≤ baseline +1pp
- Window complete: minimum days AND minimum sample size reached

## Iterate triggers (ANY)

- Success rate 50-80% of target → diagnose specific friction (funnel analysis), fix, extend window
- Adoption low but VVE-per-user high → niche feature: consider targeted exposure rather than kill
- Single guardrail mildly breached → investigate before deciding

## Kill / rollback triggers (ANY — pre-authorized)

- Core VVE rate drops >10% vs baseline
- Error/`feature_failed` rate >2× baseline
- Feature success rate <50%
- Crash-level bug reports
- Store review rejection tied to the feature

## Decision authority

- Agent recommends with evidence; human approves kill/promote decisions
- Kill execution: flag off (immediate) → deprecation flow → removal in next MINOR
- Emergency rollback (broken release): bypass experiment criteria — go straight to `/release-management` Level 1-3

## Post-decision

Record: hypothesis, window, sample sizes, metric values, decision, follow-up. This log is the experiment's institutional memory.
