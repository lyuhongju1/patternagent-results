# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. One candidate, a link between g1 and g3 when rows are sorted by g1, passed the exploration threshold. It did not hold on the held-out data. The follow-up tests on g2 by cat and on g3 with logn were not significant. The data look like independent columns with no row-order structure. I can't rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S9: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.46e-01)
