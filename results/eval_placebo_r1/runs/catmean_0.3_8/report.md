# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The two candidates that reached confirmation did not hold on the held-out part. The follow-up tests on the other leads did not reproduce them either. The data is consistent with independent columns in random row order, with no detectable links between the categorical, integer and continuous columns. This does not prove that no weak structure exists. It only means these tests found none that survived the multiple-testing correction and held-out check.

## Confirmed (0)

## Failed confirmation (2)

- S7: sort_by(by=['g3']) | permute_column(col=g3) (held-out p = 1.15e-01)
- S16: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 2.15e-01)
