# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed pattern is row-order dependence in g3 (drift or serial correlation). The whole-table row-order result comes from the same effect. No confirmed links between columns, and none for cat or int. The tests did not separate a trend from local autocorrelation, and they cannot rule out weak effects.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than with rows shuffled. The per-column tests show this comes from g3. The other columns showed no row-order structure.

- origin: survey
- exploration: 83.4 bits saved, p = 1.95e-07
- held-out: 49.2 bits saved, z = 2.95, p = 3.14e-03 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring values are related, as with a slow drift or serial dependence, so the column compresses better in its original order than after shuffling the rows. This held on the held-out part.

- origin: focused
- exploration: 112.7 bits saved, p = 4.24e-52
- held-out: 36.5 bits saved, z = 6.21, p = 5.21e-10 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
