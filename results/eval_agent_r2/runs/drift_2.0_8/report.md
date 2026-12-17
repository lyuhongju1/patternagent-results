# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 follows the row order, with neighbouring rows taking similar values, and this explains the whole-table order effect. The tests found no order structure in the other columns. They found no reliable links between columns. A weak link between cat and logn did not pass the multiple-testing threshold. I did not characterise the form of the g3 dependence (drift, autocorrelation or regimes).

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests show this comes from a single column, g3, and not from links between columns.

- origin: survey
- exploration: 202.2 bits saved, p = 7.36e-16
- held-out: 72.8 bits saved, z = 3.76, p = 1.67e-04 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own depends on row order: nearby rows have similar values, like a slow drift or serial dependence. This held on the held-out data. The other columns showed no such order structure.

- origin: focused
- exploration: 182.7 bits saved, p = 6.71e-183
- held-out: 76.0 bits saved, z = 13.28, p = 2.87e-40 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
