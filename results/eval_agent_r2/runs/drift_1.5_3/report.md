# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's one confirmed pattern is row-order dependence in g3, which looks like a smooth or autocorrelated series. We found no confirmed links between columns and no order structure in g1, g2, logn, int or cat. The exact form of the g3 dependence (drift, autoregression, or blocks) was not pinned down. Weak hints involving int, cat and g2 did not reach significance.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests place this order structure in the g3 column.

- origin: survey
- exploration: 184.8 bits saved, p = 1.81e-09
- held-out: 114.5 bits saved, z = 7.38, p = 1.62e-13 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has structure along the row order: nearby rows have similar values, as with a slow drift or autocorrelated series. It held on the held-out data. The same test on the other columns found nothing.

- origin: focused
- exploration: 92.7 bits saved, p = 4.54e-43
- held-out: 38.1 bits saved, z = 6.82, p = 8.95e-12 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
