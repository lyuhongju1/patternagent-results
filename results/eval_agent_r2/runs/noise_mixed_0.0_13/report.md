# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate, a link between the category column and the small-integer column, looked promising in the exploration part but did not hold on the held-out part, so it is most likely chance. Nothing else stood out: row order, the numeric columns and the other cross-column links showed no reliable structure. The data looks like largely independent columns. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (1)

- F27: sort_by(by=['cat'],keep=['int']) | permute_column(col=int) (held-out p = 1.00e+00)
