# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed pattern is row-order structure in g3 alone. The whole-table order signal from the survey did not replicate on its own. It was most likely driven by g3. No links between columns were found, and no order structure appeared in g1, g2, logn, int or cat.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring rows have related values, as in a slow drift or autocorrelation, so the column compresses much better in its given order than after shuffling rows. This held on the held-out data. The other columns showed no such order structure.

- origin: focused
- exploration: 129.7 bits saved, p = 1.61e-80
- held-out: 46.7 bits saved, z = 8.41, p = 4.20e-17 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 7.38e-01)
