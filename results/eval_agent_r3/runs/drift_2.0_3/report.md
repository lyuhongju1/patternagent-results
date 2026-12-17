# Pattern report (table)

Tests run on the exploration part: 32 (26 survey, 6 focused). Candidate threshold p < 3.13e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is order dependence in g3, which behaves like a smooth or serially correlated series. The other columns showed no confirmed order structure. No links between columns were found: sorting or clustering by category, integer, g1, g2 or logn gave nothing. The weak signals in cat and int along row order did not pass the corrected threshold, so I treat them as unconfirmed.

## Confirmed (2)

### S1: identity | permute_rows

The table as a whole compresses better in its given row order than after shuffling whole rows, so neighbouring rows resemble each other. The follow-up tests trace this to a single column, g3.

- origin: survey
- exploration: 268.9 bits saved, p = 2.56e-24
- held-out: 106.7 bits saved, z = 5.34, p = 9.23e-08 (threshold 5.00e-03)

### F29: select(cols=['g3']) | permute_rows

The g3 column on its own compresses much better in its given order than when its rows are shuffled. Its values change gradually from row to row, as with a slow drift or serial correlation, rather than being independent draws. The pattern held on the held-out part of the data.

- origin: focused
- exploration: 219.5 bits saved, p < 1e-300
- held-out: 85.1 bits saved, z = 17.86, p = 2.30e-71 (threshold 5.00e-03)

## Failed confirmation (0)

(none)
