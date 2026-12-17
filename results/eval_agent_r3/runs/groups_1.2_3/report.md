# Pattern report (table)

Tests run on the exploration part: 31 (26 survey, 5 focused). Candidate threshold p < 3.23e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 depend on each other, and this held on the held-out data. Each pair is linked, and the link shows up when rows are sorted by one column and another is compared against its shuffle. A plain test of all three together against independent shuffles showed nothing. The dependence is therefore probably not a simple linear correlation. The cluster-based findings most likely come from this same g-column link. One cluster finding did not confirm. The data gave no evidence that cat, int or logn relate to the g columns or to each other. It also gave no evidence of structure in row order. I did not work out the exact form of the g-column dependence.

## Confirmed (13)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to the other columns, mainly the g columns.

- origin: survey
- exploration: 643.3 bits saved, p = 5.62e-176
- held-out: 227.9 bits saved, z = 14.84, p = 7.87e-50 (threshold 7.14e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than when g2 is shuffled. g2 is tied to the other columns, mainly the g columns.

- origin: survey
- exploration: 482.5 bits saved, p = 6.66e-98
- held-out: 104.6 bits saved, z = 6.77, p = 1.29e-11 (threshold 7.14e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. g1 is tied to the other columns, mainly g2 and g3.

- origin: survey
- exploration: 680.7 bits saved, p < 1e-300
- held-out: 218.1 bits saved, z = 15.26, p = 1.48e-52 (threshold 7.14e-04)

### S17: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows sorted by g3, g2 compresses better than it does when g3 is shuffled. g2 and g3 are linked.

- origin: survey
- exploration: 154.0 bits saved, p = 1.71e-96
- held-out: 44.0 bits saved, z = 7.86, p = 3.74e-15 (threshold 7.14e-04)

### S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows sorted by g3, g1 compresses better than it does when g3 is shuffled. g1 and g3 are linked.

- origin: survey
- exploration: 375.8 bits saved, p < 1e-300
- held-out: 160.7 bits saved, z = 32.69, p = 2.31e-234 (threshold 7.14e-04)

### S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

With rows sorted by g2, g1 compresses better than it does when g2 is shuffled. g1 and g2 are linked.

- origin: survey
- exploration: 296.1 bits saved, p < 1e-300
- held-out: 103.6 bits saved, z = 19.30, p = 5.84e-83 (threshold 7.14e-04)

### S23: cluster(k=2,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

Grouping rows by similarity in cat, g3 and g1 also makes logn, g2 and int more compressible. This is most likely because g1 and g3 are linked to g2. It does not show that cat, logn or int matter.

- origin: survey
- exploration: 315.9 bits saved, p = 4.82e-130
- held-out: 120.6 bits saved, z = 11.56, p = 6.84e-31 (threshold 7.14e-04)

### S24: cluster(k=2,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int'])

Grouping rows by similarity in logn, g2 and int also makes cat, g3 and g1 more compressible. This is most likely because g2 is linked to g1 and g3. It does not show that cat, logn or int matter.

- origin: survey
- exploration: 353.0 bits saved, p = 1.77e-97
- held-out: 133.9 bits saved, z = 12.90, p = 4.73e-38 (threshold 7.14e-04)

### S25: cluster(k=4,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

A finer grouping by cat, g3 and g1 again makes logn, g2 and int more compressible. This most likely reflects the link among the g columns.

- origin: survey
- exploration: 276.7 bits saved, p = 6.16e-63
- held-out: 82.8 bits saved, z = 7.39, p = 1.47e-13 (threshold 7.14e-04)

### F28: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_columns(cols=['g2', 'g3'])

With rows sorted by g1, g2 and g3 together compress better than when the pair is shuffled as a unit against g1. g1 shares structure with g2 and g3.

- origin: focused
- exploration: 634.5 bits saved, p < 1e-300
- held-out: 224.5 bits saved, z = 42.86, p < 1e-300 (threshold 7.14e-04)

### F29: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

With rows sorted by g3, g2 compresses better than when g2 is shuffled. g2 depends on g3.

- origin: focused
- exploration: 153.5 bits saved, p = 5.67e-136
- held-out: 43.9 bits saved, z = 9.21, p = 3.38e-20 (threshold 7.14e-04)

### F30: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

With rows sorted by g1, g3 compresses better than when g3 is shuffled. g3 depends on g1.

- origin: focused
- exploration: 379.0 bits saved, p < 1e-300
- held-out: 147.7 bits saved, z = 33.41, p = 1.07e-244 (threshold 7.14e-04)

### F31: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g2)

With rows sorted by g1, g2 compresses better than when g2 is shuffled. g2 depends on g1.

- origin: focused
- exploration: 289.5 bits saved, p < 1e-300
- held-out: 102.7 bits saved, z = 19.81, p = 2.65e-87 (threshold 7.14e-04)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int']) (held-out p = 4.10e-03)
