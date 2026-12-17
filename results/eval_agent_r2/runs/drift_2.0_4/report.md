# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is row-order dependence in g3, which also accounts for the whole-table row-order result. The other columns (int, g1, g2, logn, cat) showed no row-order structure on their own. No links between columns survived testing. The tests do not say what form the g3 dependence takes, for example drift or short-range correlation.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than when whole rows are shuffled, so the row order carries structure. The single-column tests trace this to the g3 column.

- origin: survey
- exploration: 303.2 bits saved, p = 5.16e-28
- held-out: 121.0 bits saved, z = 7.02, p = 2.17e-12 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own is ordered along the rows. Neighbouring values resemble each other, as with a slow drift or serial correlation, and shuffling the rows destroys this. It held on the held-out part of the data.

- origin: focused
- exploration: 214.5 bits saved, p = 1.59e-219
- held-out: 75.6 bits saved, z = 15.09, p = 1.89e-51 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
