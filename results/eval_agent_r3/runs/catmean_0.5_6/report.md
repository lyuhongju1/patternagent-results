# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one real pattern: category is linked to g3, so g3 has a different typical level in different categories. All four confirmed findings describe this link. The data does not show convincing links of g1, g2, logn or int to anything else, and it shows no row-order structure. A weak g2 and logn link was not significant.

## Confirmed (4)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category makes the whole table compress better than when the category labels are shuffled, so category is tied to the other columns. The g3 column is the main source of this link.

- origin: survey
- exploration: 87.9 bits saved, p = 1.11e-09
- held-out: 63.4 bits saved, z = 4.86, p = 1.18e-06 (threshold 2.50e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 compresses the table better than when g3 is shuffled, so g3 is linked to other columns. The category column accounts for this link.

- origin: survey
- exploration: 100.6 bits saved, p = 3.46e-08
- held-out: 112.0 bits saved, z = 6.84, p = 7.86e-12 (threshold 2.50e-03)

### S9: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Within category groups, g3 values are more alike than expected by chance, so g3 has a different typical level in different categories.

- origin: survey
- exploration: 108.5 bits saved, p = 3.02e-50
- held-out: 77.9 bits saved, z = 15.08, p = 2.05e-51 (threshold 2.50e-03)

### F27: sort_by(by=['g3'],keep=['cat']) | permute_column(col=cat)

Ordered by g3, the category labels fall into runs rather than mixing at random. This is the same category-to-g3 link seen from the other direction.

- origin: focused
- exploration: 99.0 bits saved, p = 5.37e-179
- held-out: 51.2 bits saved, z = 12.50, p = 7.18e-36 (threshold 2.50e-03)

## Failed confirmation (0)

(none)
