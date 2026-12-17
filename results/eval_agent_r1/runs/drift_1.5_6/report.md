# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one confirmed pattern: g3 is ordered along the rows, with neighbouring values similar. The other columns (logn, g1, g2) showed no order structure on their own. No links between columns were found, and cat and int showed only a weak, unconfirmed hint of runs. The tests do not say what kind of sequential process drives g3, such as a trend or autocorrelation.

## Confirmed (2)

### S1: identity | permute_rows

The table compresses better in its given row order than with rows shuffled, so neighbouring rows resemble each other. The follow-up tests trace this to the g3 column.

- origin: survey
- exploration: 170.8 bits saved, p = 7.51e-10
- held-out: 88.1 bits saved, z = 4.46, p = 8.02e-06 (threshold 5.00e-03)

### F30: select(cols=['g3']) | permute_rows

The g3 column on its own has sequential structure. Its values change smoothly along the row order, as in a drift or autocorrelation, rather than jumping independently from row to row. This held on the held-out part of the data.

- origin: focused
- exploration: 113.7 bits saved, p = 3.01e-88
- held-out: 49.2 bits saved, z = 7.68, p = 1.65e-14 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
