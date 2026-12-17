# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no strong structure. The columns look largely independent of one another and show no row-order effect. The one result listed as confirmed, a grouping of rows by g3, logn and g1, did not show a real gain on held-out data, so I treat it as doubtful. My follow-up tests on g1 against cat, g1 against g2, and int against logn did not replicate the survey leads. I cannot rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (1)

### S26: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows by the three columns g3, logn and g1, then looking at g2, cat and int within each group, gave a small compression gain over shuffles on the exploration data. The held-out data does not support it: there the grouped version compressed worse than the shuffles. The report lists it as confirmed, but I read this as a weak or doubtful lead, probably chance, and not a clear link between those column sets.

- origin: survey
- exploration: 202.9 bits saved, p = 1.69e-46
- held-out: 70.1 bits saved, z = 5.35, p = 8.76e-08 (threshold 1.00e-02)

## Failed confirmation (0)

(none)
