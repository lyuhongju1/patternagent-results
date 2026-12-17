# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is row-order dependence in g3, where neighbouring rows have similar values. It explains the table-wide row-order result. The data does not show reliable links between columns. It also shows no order structure in logn, g1, g2, int or cat, and no dependence of g2 on the other columns. The survey and focused tests did not detect any of these, but weak effects could still have gone undetected.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows. So the order of the rows carries structure. The follow-up tests trace this to a single column, g3.

- origin: survey
- exploration: 170.8 bits saved, p = 7.51e-10
- held-out: 88.1 bits saved, z = 4.46, p = 8.02e-06 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own compresses better in its given order than when its rows are shuffled. Neighbouring values are related, which fits a slow drift or serial dependence along the row index. This held on the held-out part. The other columns showed no such order effect.

- origin: focused
- exploration: 113.7 bits saved, p = 3.01e-88
- held-out: 49.2 bits saved, z = 7.68, p = 1.65e-14 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
