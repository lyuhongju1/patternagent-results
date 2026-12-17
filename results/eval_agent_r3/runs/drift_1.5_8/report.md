# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: row-order dependence in g3, where nearby rows have similar values. It held on held-out data. The other columns (g1, g2, logn, int, cat) showed no order structure. No links between columns were found, though the tests for them were limited, so weak links could remain undetected.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests traced this to a single column, g3, and found no sign of it in the others.

- origin: survey
- exploration: 190.3 bits saved, p = 3.21e-11
- held-out: 81.9 bits saved, z = 4.34, p = 1.40e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is ordered in a way shuffling destroys. Its values drift or persist from one row to the next, like a serially correlated series, and this held on the held-out data. The data doesn't tell us the exact form, such as smooth drift or autoregression.

- origin: focused
- exploration: 122.4 bits saved, p = 9.70e-71
- held-out: 33.2 bits saved, z = 6.44, p = 1.18e-10 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
