# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's one confirmed structure is row-order dependence, and it comes from g3, which behaves like a smooth or serially correlated series. The other columns (g1, g2, logn, cat, int) showed no confirmed order structure. The survey found no confirmed links between columns. I did not characterise the exact form of the g3 dependence, for example whether it is a drift or autocorrelation.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests on single columns trace this to the g3 column.

- origin: survey
- exploration: 268.9 bits saved, p = 2.56e-24
- held-out: 106.7 bits saved, z = 5.34, p = 9.23e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has order structure. Its values drift or persist from one row to the next, so each value resembles the ones next to it. This held on the held-out part of the data.

- origin: focused
- exploration: 219.5 bits saved, p < 1e-300
- held-out: 85.1 bits saved, z = 17.86, p = 2.30e-71 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
