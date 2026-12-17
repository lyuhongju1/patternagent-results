# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 depends on row order, so nearby rows have similar values. The whole-table row-order result is most likely this same effect. The tests found no reliable structure in the other columns' row order. They also found no reliable links between columns, though the survey's tests of those links were few and coarse. I did not characterise the exact form of the g3 structure (drift, autocorrelation or regimes).

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests on single columns point to g3 as the source of this order structure.

- origin: survey
- exploration: 118.3 bits saved, p = 1.42e-05
- held-out: 72.1 bits saved, z = 4.32, p = 1.57e-05 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has structure along the row order. Its values are related to those of nearby rows, as with a slow drift or serial correlation. This held on the held-out data.

- origin: focused
- exploration: 101.3 bits saved, p = 7.95e-43
- held-out: 56.5 bits saved, z = 9.64, p = 5.19e-22 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
