# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

Nothing was confirmed. The one candidate was a possible link between the category column and the other columns. It did not hold on the held-out data, so it is most likely a chance result. The tests found no reliable structure in row order, in links between the numeric columns, or in links between the numeric columns and the integer column. The data are consistent with independent columns. This does not rule out weak effects that this sample size could not detect.

## Confirmed (0)

## Failed confirmation (1)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.00e+00)
