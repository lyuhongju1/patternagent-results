# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a possible link between the category column and g1, failed on the held-out part. The other survey results looked like noise. The data is consistent with independent columns and no row-order structure. This does not rule out weak effects that these tests were too few or too coarse to detect.

## Confirmed (0)

## Failed confirmation (2)

- S19: sort_by(by=['cat'],keep=['g1']) | permute_column(col=cat) (held-out p = 3.69e-01)
- F27: sort_by(by=['cat'],keep=['g1']) | permute_column(col=cat) (held-out p = 3.69e-01)
