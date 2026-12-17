# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that reached confirmation did not hold on the held-out data. The survey and my follow-up tests found no reliable link between the columns, and no row-order structure. The data looks consistent with independent columns. This does not rule out weak effects that these tests were too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- S16: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3) (held-out p = 1.23e-01)
