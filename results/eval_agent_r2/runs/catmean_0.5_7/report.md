# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The one real pattern is a link between g3 and the category column cat. Each category has its own typical g3 range, and all four confirmed findings are views of this same link. I found no link of logn, g1, g2 or int to the other columns, and no row-order structure. The cluster result did not hold up on held-out data. The data do not show the direction or mechanism of the g3–cat link, only that it exists.

## Confirmed (4)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table more compressible than when g3 is shuffled. The g3 column has structure of its own, and it is linked to the other columns, most clearly cat.

- origin: survey
- exploration: 184.0 bits saved, p = 8.45e-20
- held-out: 113.8 bits saved, z = 6.81, p = 9.57e-12 (threshold 2.00e-03)

### S7: sort_by(by=['cat']) | permute_column(col=cat)

Sorting by cat groups the table better than a shuffled cat does. The category labels are tied to values in the other columns, mainly g3, and are not assigned at random.

- origin: survey
- exploration: 67.6 bits saved, p = 2.18e-08
- held-out: 59.0 bits saved, z = 4.87, p = 1.09e-06 (threshold 2.00e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are ordered by g3, the cat labels become much more predictable than if g3 were shuffled. Nearby g3 values tend to share a category, so the category depends on g3.

- origin: survey
- exploration: 139.7 bits saved, p = 1.23e-181
- held-out: 58.5 bits saved, z = 15.38, p = 2.11e-53 (threshold 2.00e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

When rows are grouped by cat, g3 values within each group compress better than with shuffled labels. Each category has its own typical g3 range.

- origin: focused
- exploration: 96.8 bits saved, p = 4.35e-70
- held-out: 27.8 bits saved, z = 5.25, p = 1.55e-07 (threshold 2.00e-03)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g2', 'g1', 'cat'],on=['int', 'g3', 'logn']) | permute_columns(cols=['int', 'g3', 'logn']) (held-out p = 4.76e-03)
