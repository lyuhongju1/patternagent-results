# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

No pattern was confirmed. The one candidate, a link between the category column and the other columns, did not hold on the held-out data. Follow-up tests pointed weakly at the skewed positive column but were not significant after correction. The data are consistent with independent columns and random row order. This does not rule out small effects that this sample was too small to detect.

## Confirmed (0)

## Failed confirmation (1)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.00e+00)
