# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one clear structure. The category column is linked to g3, and g3 also has a link to other columns that held up in the held-out data. The data does not show reliable links involving g1 or int. It also shows no reliable row-order structure. A possible tail link between g2 and logn was weak and did not survive correction. I did not work out the exact form of the category and g3 difference, such as a shift in level or in spread.

## Confirmed (3)

### S2: sort_by(by=['cat']) | permute_column(col=cat)

Grouping rows by category makes the whole table compress better than it does when the category labels are shuffled. So category is linked to the other columns. The strongest link is to g3, as the third finding shows.

- origin: survey
- exploration: 87.9 bits saved, p = 1.11e-09
- held-out: 63.4 bits saved, z = 4.86, p = 1.18e-06 (threshold 3.33e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than it does when g3 is shuffled. So g3 is tied to at least one other column. This test does not say which one. It may overlap with the category link.

- origin: survey
- exploration: 100.6 bits saved, p = 3.46e-08
- held-out: 112.0 bits saved, z = 6.84, p = 7.86e-12 (threshold 3.33e-03)

### S9: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

The g3 values differ by category. When rows are grouped by category, g3 compresses much better than when the category labels are shuffled. This is the clearest and strongest pattern in the data. For example, g3 may have a different typical level or spread in each category.

- origin: survey
- exploration: 108.5 bits saved, p = 3.02e-50
- held-out: 77.9 bits saved, z = 15.08, p = 2.05e-51 (threshold 3.33e-03)

## Failed confirmation (0)

(none)
