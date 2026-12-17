# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is serial dependence in g3 along the row order. The table-wide row-order effect comes from this column. The other columns (g1, g2, logn, cat, int) showed no row-order structure. Sorting and clustering tests found no reliable links between columns. This does not rule out weak or nonlinear cross-column relations that these tests were too weak to see.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with rows shuffled, so neighbouring rows are related. Follow-up single-column tests trace this to the g3 column.

- origin: survey
- exploration: 290.0 bits saved, p = 3.86e-27
- held-out: 86.4 bits saved, z = 4.86, p = 1.20e-06 (threshold 5.00e-03)

### F28: select(cols=['g3']) | permute_rows

The g3 column on its own has strong row-order structure: values near each other in the table are similar, as with a slowly drifting or autocorrelated series. This held on the held-out part of the data.

- origin: focused
- exploration: 251.9 bits saved, p < 1e-300
- held-out: 81.8 bits saved, z = 16.07, p = 3.91e-58 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
