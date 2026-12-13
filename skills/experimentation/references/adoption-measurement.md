# Adoption measurement

## Baseline discipline

Always compare like-for-like:

- Same metric definition before/after (event schema changes break comparability — version your taxonomy)
- Same window length (7d vs 7d, not 7d vs 30d)
- Same segment composition where possible

## Metrics that matter for feature decisions

| Question | Metric |
|---|---|
| Did they find it? | feature exposure → first-use rate |
| Did they use it repeatedly? | VVEs per exposed user per week |
| Did it work? | feature success rate (VVEs / attempts) |
| Did it hurt anything? | core VVE delta, error delta, retention delta |
| Who uses it? | locale/browser/platform breakdown (non-identifying) |

## Confounders to check before attributing causation

- Store featuring / placement changes (install spikes ≠ feature effect)
- Seasonal usage patterns (dev tools spike on workdays)
- Competitor releases or outages
- Locale mix shifts (new locale launch changes averages)
- Version adoption lag — old versions still dominate early metrics; segment by app version where possible

## Reading the data honestly

- Report sample sizes with every number
- Distinguish "no evidence of effect" from "evidence of no effect" — small samples can't prove a null
- Segment before concluding: a flat overall metric can hide a strong positive in one locale and negative in another
