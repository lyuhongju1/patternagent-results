# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed relationship: g1 and g3 are dependent on each other. The tests did not find that g2, int, logn or cat are tied to the other columns. They did not find row-order structure, and g2 did not depend jointly on g1 and g3 in the one test of that. The tests were few, so weak effects could still be missed.

## Confirmed (3)

### S5: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the table compress better than when g1 is shuffled. So g1 is tied to the other columns, and the link held on the held-out part.

- origin: survey
- exploration: 91.8 bits saved, p = 6.11e-05
- held-out: 74.2 bits saved, z = 4.29, p = 1.79e-05 (threshold 3.33e-03)

### S14: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting rows by g3 puts similar g1 values next to each other. g1 and g3 move together, and this held on the held-out part.

- origin: survey
- exploration: 48.1 bits saved, p = 1.64e-11
- held-out: 36.3 bits saved, z = 7.40, p = 1.37e-13 (threshold 3.33e-03)

### F28: sort_by(by=['g3'],keep=['g1']) | permute_columns(cols=['g1'])

This is the same g1-g3 link, tested by shuffling g1 against the other columns. It gave the same result and held on the held-out part.

- origin: focused
- exploration: 47.9 bits saved, p = 7.73e-13
- held-out: 36.0 bits saved, z = 7.34, p = 2.17e-13 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
