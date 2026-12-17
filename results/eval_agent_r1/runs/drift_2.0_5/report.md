# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data's one confirmed pattern is that the row order matters, and the source is g3, which varies smoothly or persistently from row to row. The other columns (int, cat, logn, g2, and g1 alone) showed no reliable order structure. No cross-column links, such as group-dependent shifts by cat or int, survived correction. I did not characterise the exact form of the g3 dependence, for example a trend versus autocorrelation.

## Confirmed (3)

### S1: identity | permute_rows

The full table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. The single-column tests suggest this comes mainly from g3.

- origin: survey
- exploration: 273.3 bits saved, p = 1.97e-33
- held-out: 173.8 bits saved, z = 8.92, p = 4.61e-19 (threshold 3.33e-03)

### F31: select(cols=['g1', 'g3']) | permute_rows

The g1 and g3 pair keeps its row-order structure on held-out data. Single-column tests point to g3 as the source, because g1 alone showed no reliable order effect.

- origin: focused
- exploration: 139.1 bits saved, p = 6.02e-91
- held-out: 44.2 bits saved, z = 8.65, p = 5.10e-18 (threshold 3.33e-03)

### F33: select(cols=['g3']) | permute_rows

g3 on its own is strongly ordered along the rows. Nearby rows have similar values, like a slow drift or serial dependence, and this held on the held-out data.

- origin: focused
- exploration: 194.7 bits saved, p = 1.12e-197
- held-out: 84.1 bits saved, z = 13.37, p = 8.95e-41 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
