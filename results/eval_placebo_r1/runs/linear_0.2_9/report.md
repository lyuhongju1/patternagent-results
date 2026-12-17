# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Nothing was confirmed. The one candidate, a possible link between g1 and g3, did not hold on the held-out data. The tests found no reliable links between columns and no structure in row order. They do not rule out weak effects that these tests were too coarse to detect. The data are consistent with mostly independent columns.

## Confirmed (0)

## Failed confirmation (1)

- S18: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1) (held-out p = 2.15e-01)
