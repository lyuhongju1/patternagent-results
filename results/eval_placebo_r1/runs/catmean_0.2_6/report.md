# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The candidates involving the category column and g3 did not hold on the held-out data. The exploration data showed no reliable links between columns and no structure in row order. Within what was tested, the data is consistent with independent noise. This does not rule out weak effects that these tests were too coarse or too few to detect.

## Confirmed (0)

## Failed confirmation (3)

- S5: sort_by(by=['cat']) | permute_column(col=cat) (held-out p = 5.54e-01)
- S20: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat) (held-out p = 1.00e+00)
- F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=g3) (held-out p = 9.23e-01)
