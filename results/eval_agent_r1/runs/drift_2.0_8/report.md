# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one confirmed pattern is row-order structure in g3, which also accounts for the whole-table row-order result. The other columns (g1, g2, cat, int, logn) showed no order structure. No reliable links between columns were found. A weak hint of a cat and logn link did not survive the multiple-testing correction. The tests do not say what form the g3 order structure takes (trend, autocorrelation or blocks).

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than after whole rows are shuffled, so neighbouring rows are related. The single-column tests show this comes from the g3 column.

- origin: survey
- exploration: 202.2 bits saved, p = 7.36e-16
- held-out: 72.8 bits saved, z = 3.76, p = 1.67e-04 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own compresses better in its original order than when shuffled. Its values change gradually along the rows, for example through drift or autocorrelation, instead of being independent draws. The result held on the held-out part.

- origin: focused
- exploration: 182.7 bits saved, p = 6.71e-183
- held-out: 76.0 bits saved, z = 13.28, p = 2.87e-40 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
