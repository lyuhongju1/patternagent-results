# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed pattern is that g3 has order structure: its values change smoothly or are serially dependent along the rows. The row-order result for the whole table comes from g3. We found no row-order structure in the other columns. We found no links between columns, or between categories and the continuous columns. The tests did not tell a smooth trend apart from short-range autocorrelation. Weak effects could have been missed.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after whole rows are shuffled, so the row order carries structure. The follow-up tests trace this to a single column, g3, rather than to links between columns.

- origin: survey
- exploration: 290.0 bits saved, p = 3.86e-27
- held-out: 86.4 bits saved, z = 4.86, p = 1.20e-06 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own is much more compressible in its original order than when shuffled. Neighbouring values are similar, which fits a slow drift or serial dependence along the rows. The finding held on the held-out part of the data.

- origin: focused
- exploration: 251.9 bits saved, p < 1e-300
- held-out: 81.8 bits saved, z = 16.07, p = 3.91e-58 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
