# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that reached confirmation, a link between g3 and cat, did not hold on the held-out part. The exploration tests showed no reliable dependence among the columns and no row-order structure. The data is consistent with independent columns. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S10: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3) (held-out p = 1.30e-01)
