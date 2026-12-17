# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The confirmed structure is a single link between g3 and the category column. g3's values differ by category, and the effect holds on held-out data. The other columns (int, g1, g2, logn) showed no confirmed links, and neither did row order. A cluster-based result did not pass confirmation. The data does not show whether the g3 difference is in location or spread, because I did not test that directly.

## Confirmed (5)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. So g3 is tied to at least one other column. The next findings point to cat.

- origin: survey
- exploration: 184.0 bits saved, p = 8.45e-20
- held-out: 113.8 bits saved, z = 6.81, p = 9.57e-12 (threshold 1.67e-03)

### S7: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category gives better compression than shuffling the category column. The category is linked to other columns, mainly g3.

- origin: survey
- exploration: 67.6 bits saved, p = 2.18e-08
- held-out: 59.0 bits saved, z = 4.87, p = 1.09e-06 (threshold 1.67e-03)

### S19: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

When rows are ordered by g3, the category column is more predictable than it is with g3 shuffled. Different categories tend to sit at different g3 values.

- origin: survey
- exploration: 139.7 bits saved, p = 1.23e-181
- held-out: 58.5 bits saved, z = 15.38, p = 2.11e-53 (threshold 1.67e-03)

### F27: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

When rows are grouped by category, g3 compresses better than when the category labels are shuffled. This confirms that g3's values depend on the category.

- origin: focused
- exploration: 96.8 bits saved, p = 4.35e-70
- held-out: 27.8 bits saved, z = 5.25, p = 1.55e-07 (threshold 1.67e-03)

### F28: sort_by(by=['g3'],keep=['cat', 'g2']) | permute_column(col=g3)

With rows ordered by g3, the category and g2 columns together compress better than with g3 shuffled. This fits the g3-category link. The test does not show that g2 adds anything of its own.

- origin: focused
- exploration: 178.3 bits saved, p = 1.47e-36
- held-out: 108.8 bits saved, z = 8.53, p = 1.42e-17 (threshold 1.67e-03)

## Failed confirmation (1)

- S25: cluster(k=4,keep=['g2', 'g1', 'cat'],on=['int', 'g3', 'logn']) | permute_columns(cols=['int', 'g3', 'logn']) (held-out p = 4.76e-03)
