# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. One candidate in the exploration part, a link between the category column and the other columns, did not hold on the held-out part. The data is consistent with independent columns and no row-order structure. This does not rule out weak effects that the limited number of tests could not detect.

## Confirmed (0)

## Failed confirmation (1)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.00e+00)
