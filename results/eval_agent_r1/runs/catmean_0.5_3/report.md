# Pattern report (table)

Tests run on the exploration part: 30 (26 survey, 4 focused). Candidate threshold p < 3.33e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows one confirmed structure: g3 depends on category. The other confirmed results appear to be views of that same link. No evidence was found for row-order structure, for correlations among logn, g2 and g3, or for g1 links. The four-cluster results did not hold on held-out data.

## Confirmed (6)

### S4: sort_by(by=['cat']) | permute_column(col=cat)

Grouping rows by category makes the whole table more compressible than with shuffled categories, so the category column is linked to the other columns, mainly g3.

- origin: survey
- exploration: 262.1 bits saved, p = 3.22e-24
- held-out: 145.8 bits saved, z = 8.91, p = 5.25e-19 (threshold 1.25e-03)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table more compressible than with a shuffled g3, so g3 carries information shared with other columns, chiefly the category.

- origin: survey
- exploration: 228.5 bits saved, p = 2.27e-21
- held-out: 89.1 bits saved, z = 4.64, p = 3.50e-06 (threshold 1.25e-03)

### S19: sort_by(by=['cat'],keep=['g3']) | permute_column(col=cat)

Within each category, g3 values sit at a characteristic level, so g3 differs systematically by category.

- origin: survey
- exploration: 159.3 bits saved, p = 7.86e-130
- held-out: 79.2 bits saved, z = 13.27, p = 3.48e-40 (threshold 1.25e-03)

### S24: cluster(k=2,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3'])

Grouping rows into two clusters by logn, g2 and g3 yields groups that line up with category (and perhaps int), most likely driven by g3's category dependence rather than by relations among logn, g2 and g3 themselves.

- origin: survey
- exploration: 141.1 bits saved, p = 3.17e-35
- held-out: 50.7 bits saved, z = 4.96, p = 7.05e-07 (threshold 1.25e-03)

### F29: sort_by(by=['g3'],keep=['cat']) | permute_column(col=g3)

Sorting by g3 puts similar categories next to each other, confirming the g3-category link from the other direction.

- origin: focused
- exploration: 161.2 bits saved, p < 1e-300
- held-out: 33.1 bits saved, z = 12.29, p = 1.00e-34 (threshold 1.25e-03)

### F30: sort_by(bins=4,by=['cat', 'int'],keep=['g3']) | permute_columns(cols=['cat', 'int'])

Grouping by category and the integer column together explains g3 well, but this is essentially the category effect; the integer column adds little on its own.

- origin: focused
- exploration: 140.1 bits saved, p = 7.88e-118
- held-out: 63.0 bits saved, z = 11.82, p = 3.26e-32 (threshold 1.25e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['logn', 'g2', 'g3'],on=['g1', 'cat', 'int']) | permute_columns(cols=['g1', 'cat', 'int']) (held-out p = 5.54e-01)
- S26: cluster(k=4,keep=['g1', 'cat', 'int'],on=['logn', 'g2', 'g3']) | permute_columns(cols=['logn', 'g2', 'g3']) (held-out p = 2.85e-01)
