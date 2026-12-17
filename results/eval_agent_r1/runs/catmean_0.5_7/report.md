# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data show one confirmed relationship: the category column and g3 are linked, so g3 values differ by category. The other columns (int, g1, g2, logn) showed no confirmed links, and row order showed no structure. The cluster-based finding did not hold up on held-out data. Beyond the category-g3 link, I found nothing reliable.

## Confirmed (4)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to other columns, so its values carry structure beyond chance.

- origin: survey
- exploration: 184.0 bits saved, p = 8.45e-20
- held-out: 113.8 bits saved, z = 6.81, p = 9.57e-12 (threshold 2.00e-03)

### S7: sort_by(by=['cat']) | permute_column(col=cat)

Sorting by cat compresses better than with cat shuffled. The category column is related to the other columns, most plausibly g3.

- origin: survey
- exploration: 67.6 bits saved, p = 2.18e-08
- held-out: 59.0 bits saved, z = 4.87, p = 1.09e-06 (threshold 2.00e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

With rows sorted by g3, the cat column compresses much better than when g3 is shuffled. The category tracks the value of g3, so the categories sit at different g3 levels.

- origin: survey
- exploration: 139.7 bits saved, p = 1.23e-181
- held-out: 58.5 bits saved, z = 15.38, p = 2.11e-53 (threshold 2.00e-03)

### F28: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

With rows grouped by cat, g3 compresses better than when cat is shuffled. This confirms that g3's distribution differs between categories.

- origin: focused
- exploration: 96.8 bits saved, p = 4.35e-70
- held-out: 27.8 bits saved, z = 5.25, p = 1.55e-07 (threshold 2.00e-03)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g2', 'g1', 'cat'],on=['int', 'g3', 'logn']) | permute_columns(cols=['int', 'g3', 'logn']) (held-out p = 4.76e-03)
