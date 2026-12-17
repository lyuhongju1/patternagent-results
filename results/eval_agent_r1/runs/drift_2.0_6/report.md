# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The only confirmed pattern is row-order dependence in g3. The whole-table row-order signal from the survey did not replicate on its own in the held-out part. It was most likely just the g3 effect. The data show no confirmed links between columns and no confirmed order structure in the other columns. Weaker survey hints were not significant and were not confirmed.

## Confirmed (1)

### F29: select(cols=['g3']) | permute_rows

The g3 column has structure along the row order. Neighbouring values are related, so g3 compresses much better in its given order than after the rows are shuffled. This looks like slow drift or serial dependence. It held up on the held-out part of the data. It is specific to g3: no other column showed order structure.

- origin: focused
- exploration: 236.5 bits saved, p < 1e-300
- held-out: 82.9 bits saved, z = 18.20, p = 4.86e-74 (threshold 5.00e-03)

## Failed confirmation (1)

- S1: identity | permute_rows (held-out p = 2.68e-01)
