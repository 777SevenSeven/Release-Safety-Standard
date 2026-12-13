# Hypothesis validation

## Anatomy of a good hypothesis

```
For <segment>, exposing <feature> will change <metric>
by ≥ <threshold> compared to <baseline>,
without degrading <guardrail metric>.
```

## Examples — good vs bad

| Bad (unfalsifiable) | Good (testable) |
|---|---|
| "The new popup will be better" | "Enable-flow completion ≥85% of old popup's rate" |
| "Users will like analytics" | "Settings-open rate ≥20% of actives within 30d" |
| "Extreme mode will be popular" | "Extreme-mode VVEs ≥5% of enabled-site sessions, error rate unchanged" |

## Segment definition

Who sees the experiment? Options:

- All users (release-level experiment)
- Flag-percentage rollout (deterministic bucket — see `/feature-management`)
- Locale/platform cohort

Document the segment — conclusions only apply to it.

## Guardrail metrics (always define)

- Core-feature VVE rate (did the experiment hurt the main function?)
- `feature_failed` / error rate
- Retention proxy (popup open rate, session frequency)
- Store review sentiment (qualitative guardrail)

## Sizing

Before exposure estimate: at current install base, how long until the metric has enough samples to detect the threshold? If the answer is "months", use percentage rollout or accept a longer window — don't call it at n=30.
