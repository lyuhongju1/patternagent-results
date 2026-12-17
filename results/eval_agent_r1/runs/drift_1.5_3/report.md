# Pattern report (table)

Tests run on the exploration part: 33 (26 survey, 7 focused). Candidate threshold p < 3.03e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 varies smoothly or persistently along the row order, and this accounts for the whole-table order effect. The other columns (g1, g2, logn, int, cat) showed no row-order structure, alone or together. The survey found no reliable links between columns. I did not characterize the exact form of the g3 dependence, such as drift versus autocorrelation.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows, so neighbouring rows are related. Follow-up tests traced this to the g3 column. The other columns added nothing detectable.

- origin: survey
- exploration: 184.8 bits saved, p = 1.81e-09
- held-out: 114.5 bits saved, z = 7.38, p = 1.62e-13 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own has order structure. Its values are related to those of nearby rows, as in a slow drift or serial correlation, rather than being independent draws. This held on the held-out data.

- origin: focused
- exploration: 92.7 bits saved, p = 4.54e-43
- held-out: 38.1 bits saved, z = 6.82, p = 8.95e-12 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
