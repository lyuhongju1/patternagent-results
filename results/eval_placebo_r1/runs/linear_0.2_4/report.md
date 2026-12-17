# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate that reached confirmation, a link between g3 and g1, did not hold on the held-out part. The survey's other leads, cat with logn and g2 with g1, did not replicate when I re-ran them. The data looks like largely independent columns with no row-order structure. This does not rule out weak effects that these tests were too few or too insensitive to detect.

## Confirmed (0)

## Failed confirmation (1)

- S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 3.78e-01)
