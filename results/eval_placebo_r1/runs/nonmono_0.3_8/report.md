# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

No pattern was confirmed. The one candidate, a link between g3 and g1, did not hold on the held-out part. The tests in this run found no evidence of links between columns, group differences by the categorical or integer columns, or structure along the row order. The data is consistent with independent columns. This does not rule out weak effects that these tests were too weak to detect.

## Confirmed (0)

## Failed confirmation (1)

- S8: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 5.23e-01)
