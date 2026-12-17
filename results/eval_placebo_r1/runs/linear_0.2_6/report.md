# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The two candidates that reached confirmation did not hold on the held-out data. The targeted follow-up tests found nothing either. The data look like largely independent columns, with no reliable links between the categorical, skewed, Gaussian and integer columns and no reliable row-order structure. Weak effects may exist, but this analysis cannot distinguish them from chance.

## Confirmed (0)

## Failed confirmation (2)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 1.00e+00)
- S17: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 9.23e-02)
