# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate that passed the exploration threshold did not hold on the held-out data. The follow-up tests on the two survey leads, cat with logn and int with g2, did not replicate. The data is consistent with independent columns and no row-order structure. This does not rule out weak effects that these tests were too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 1.85e-01)
