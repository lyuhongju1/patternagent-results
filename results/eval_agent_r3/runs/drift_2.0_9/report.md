# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is order dependence in g3: values near each other in the row order are similar. The table-wide row-order result is explained by g3. The other columns (g1, g2, logn, cat, int) showed no order structure by themselves. Links between columns, and links of cat or int with the continuous columns, were not detected. This does not prove they are absent, only that these tests did not find them.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with whole rows shuffled, so the row order carries structure. The single-column tests place this structure in g3.

- origin: survey
- exploration: 290.0 bits saved, p = 3.86e-27
- held-out: 86.4 bits saved, z = 4.86, p = 1.20e-06 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own compresses much better in its original order than when shuffled. Neighbouring values are related, which fits a slow drift or serial dependence along the rows. It held on the held-out part.

- origin: focused
- exploration: 251.9 bits saved, p < 1e-300
- held-out: 81.8 bits saved, z = 16.07, p = 3.91e-58 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
