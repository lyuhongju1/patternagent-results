# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate, sorting by the category column, did not hold on the held-out part. The targeted follow-up tests, which covered links between the numeric columns and logn, category against logn, and overall dependence between columns, showed no reliable structure either. The data looks like independent columns with no row-order pattern. This does not rule out weak effects that this sample size could not detect.

## Confirmed (0)

## Failed confirmation (1)

- S3: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 1.00e+00)
