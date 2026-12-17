# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The two candidates that passed the exploration threshold did not hold on the held-out data. The tests found no evidence of links between columns or of row-order structure. The data look like independent columns. This does not rule out weak effects that these tests were too coarse to detect.

## Confirmed (0)

## Failed confirmation (2)

- S6: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.92e-01)
- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 4.00e-01)
