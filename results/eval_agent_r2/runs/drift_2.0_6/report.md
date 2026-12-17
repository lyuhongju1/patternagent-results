# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is order structure in g3 along the rows. The whole-table row-order signal from the survey did not confirm on its own held-out test. It is best explained by g3 alone. No reliable links between columns were found, and no row-order structure showed up in the other columns. The weak hints involving logn and g2 did not survive correction.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring values are related, as in a slow drift or serial dependence, so the column compresses much better in its given order than after shuffling the rows. This held on the held-out data. Other columns showed no such order structure.

- origin: focused
- exploration: 236.5 bits saved, p < 1e-300
- held-out: 82.9 bits saved, z = 18.20, p = 4.86e-74 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 2.68e-01)
