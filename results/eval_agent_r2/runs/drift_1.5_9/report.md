# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is order dependence along the rows, mainly in g3. g2 showed a weaker hint of the same, but it did not reach confirmation. The tests found no confirmed links between columns, and no confirmed effect of the category or integer columns. They also found no order structure in logn, g1, cat or int. The data is mostly unstructured apart from the sequential behaviour of g3.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after the rows are shuffled, so neighbouring rows are related. Per-column tests trace most of this to g3. This test does not show which columns are responsible.

- origin: survey
- exploration: 101.5 bits saved, p = 5.09e-09
- held-out: 57.1 bits saved, z = 3.95, p = 7.83e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column has strong order structure. Values close together in the row order tend to be similar, which looks like slow drift or serial correlation. The effect held on the held-out data.

- origin: focused
- exploration: 108.1 bits saved, p = 2.43e-68
- held-out: 41.9 bits saved, z = 8.17, p = 3.21e-16 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
