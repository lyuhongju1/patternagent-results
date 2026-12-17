# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The only confirmed structure is order dependence in g3 along the rows. The other columns (g1, g2, logn, cat, int) showed no row-order structure. No links between columns were found in the tests run. This does not rule out weak or more complex relationships that these tests could not detect.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so the row order carries structure. The follow-up tests trace this to a single column, g3.

- origin: survey
- exploration: 83.4 bits saved, p = 1.95e-07
- held-out: 49.2 bits saved, z = 2.95, p = 3.14e-03 (threshold 5.00e-03)

### F27: select(cols=['g3']) | permute_rows

The g3 column on its own compresses better in its given order than when its rows are shuffled. Neighbouring g3 values resemble each other, as with a slow drift or serial dependence along the rows. This held on the held-out data.

- origin: focused
- exploration: 112.7 bits saved, p = 4.24e-52
- held-out: 36.5 bits saved, z = 6.21, p = 5.21e-10 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
