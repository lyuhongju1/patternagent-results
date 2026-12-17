# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed pattern: the g3 column has order-dependent structure, meaning nearby rows have similar values. This accounts for the whole-table row-order result. The other columns showed no reliable row-order structure. logn was borderline and did not qualify. No links between columns were confirmed. The tests did not establish the exact form of the g3 structure, whether a trend, autocorrelation or regime shifts.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after whole rows are shuffled, so neighbouring rows resemble each other. Follow-up single-column tests trace this to the g3 column, not to a link between columns.

- origin: survey
- exploration: 296.3 bits saved, p = 2.35e-32
- held-out: 160.5 bits saved, z = 5.44, p = 5.36e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has structure along the row order. Its values change smoothly or persist from one row to the next, as in a drift or serial correlation, and this holds on held-out data.

- origin: focused
- exploration: 211.5 bits saved, p = 5.28e-186
- held-out: 55.7 bits saved, z = 9.97, p = 1.97e-23 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
