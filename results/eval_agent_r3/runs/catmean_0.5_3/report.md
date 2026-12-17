# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real link between the category column and g3. A two-group structure in the numeric columns lines up with category. The finer four-cluster results did not hold on held-out data. Row order showed nothing. logn, g2, g1 and the integer column showed no clear separate links. These are associations only, not causes.

## Confirmed (5)

### S4: sort_by(by=['cat']) | permute_column(col=cat)

Sorting rows by category makes the table compress better than when category labels are shuffled. The category column is tied to the other columns, not just a random label.

- origin: survey
- exploration: 262.1 bits saved, p = 3.22e-24
- held-out: 145.8 bits saved, z = 8.91, p = 5.25e-19 (threshold 1.43e-03)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 compresses the table better than sorting after g3 is shuffled. g3 is linked to other columns, most plausibly the category.

- origin: survey
- exploration: 228.5 bits saved, p = 2.27e-21
- held-out: 89.1 bits saved, z = 4.64, p = 3.50e-06 (threshold 1.43e-03)

### S19: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Within groups of the same category, g3 values are more alike than chance. The category shifts the typical level of g3. This is the clearest single link in the data.

- origin: survey
- exploration: 159.3 bits saved, p = 7.86e-130
- held-out: 79.2 bits saved, z = 13.27, p = 3.48e-40 (threshold 1.43e-03)

### S24: cluster(k=2,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3'])

Grouping rows into two clusters using logn, g2 and g3 gives groups that also organise g1, category and the integer column. The numeric columns share a hidden two-group structure that links to the other columns, most likely through category.

- origin: survey
- exploration: 141.1 bits saved, p = 3.17e-35
- held-out: 50.7 bits saved, z = 4.96, p = 7.05e-07 (threshold 1.43e-03)

### F29: cluster(k=2,keep=['cat'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3'])

The two clusters found from logn, g2 and g3 line up with the category column. Rows in the same cluster tend to share categories.

- origin: focused
- exploration: 90.9 bits saved, p = 5.77e-151
- held-out: 24.3 bits saved, z = 7.89, p = 3.10e-15 (threshold 1.43e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['logn', 'g2', 'g3'],on=['g1', 'cat', 'int']) | permute_columns(cols=['g1', 'cat', 'int']) (held-out p = 5.54e-01)
- S26: cluster(k=4,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3']) (held-out p = 2.85e-01)
