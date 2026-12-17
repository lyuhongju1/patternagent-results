# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One early hint linked g1 to the category column. It did not hold on the held-out data, so it is probably chance. I found no evidence of row-order structure or of links among the other columns. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- S19: sort_by(by=['g1'],keep=['cat']) | permute_column(col=g1) (held-out p = 1.23e-01)
