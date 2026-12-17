# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 is ordered along the rows, so nearby rows have similar values. This explains the whole-table row-order result. The other columns (int, g1, logn, cat, g2) showed no row-order structure. No link between columns survived the multiple-testing correction. A weak hint of a cat-g2 link did not reach significance. The tests do not say what form the g3 ordering takes (drift, cycle or autocorrelation), and weak effects may have gone undetected.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with rows shuffled, so the row order carries structure. The follow-up tests trace this to a single column, g3, and found none in the other columns.

- origin: survey
- exploration: 118.3 bits saved, p = 1.42e-05
- held-out: 72.1 bits saved, z = 4.32, p = 1.57e-05 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own compresses better in its original order than when shuffled. Neighbouring rows have related g3 values, which looks like slow drift or serial correlation along the row order. This held on the held-out part too.

- origin: focused
- exploration: 101.3 bits saved, p = 7.95e-43
- held-out: 56.5 bits saved, z = 9.64, p = 5.19e-22 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
