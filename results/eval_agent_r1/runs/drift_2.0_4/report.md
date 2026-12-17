# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is row-order dependence in g3 only. The other columns showed no order structure on their own, and no cross-column links survived. These tests did not characterise the exact form of the g3 dependence (drift versus short-range autocorrelation). Weak hints elsewhere were not confirmed.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests trace this to the g3 column.

- origin: survey
- exploration: 303.2 bits saved, p = 5.16e-28
- held-out: 121.0 bits saved, z = 7.02, p = 2.17e-12 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is ordered along the rows. Nearby rows have similar values, which looks like a slow drift or autocorrelation rather than independent noise. The pattern held on the held-out part of the data.

- origin: focused
- exploration: 214.5 bits saved, p = 1.59e-219
- held-out: 75.6 bits saved, z = 15.09, p = 1.89e-51 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
