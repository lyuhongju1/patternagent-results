# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that went to confirmation, a link between g3 and g1, did not hold on the held-out part. The direct tests of g1 with g2 and of int with cat also showed nothing. The data look like largely independent columns with no row-order structure. I can't rule out weak effects, because I ran only a small number of follow-up tests.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.31e-01)
