# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one real structure: g1, g2 and g3 depend on one another, and g2 is predicted by g1 and g3 together. This held on the held-out part. The cluster-based findings most likely echo that same block. The columns cat, int and logn showed no link to the g block or to each other, and there was no row-order structure. One finer clustering finding did not hold on held-out data. This does not show the form of the g relationship, such as linear or nonlinear.

## Confirmed (10)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than shuffling g3 does, so g3 is tied to the other columns, mainly g1 and g2.

- origin: survey
- exploration: 643.3 bits saved, p = 5.62e-176
- held-out: 227.9 bits saved, z = 14.84, p = 7.87e-50 (threshold 9.09e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 compresses better than when g2 is shuffled, so g2 is tied to the other columns, mainly g1 and g3.

- origin: survey
- exploration: 482.5 bits saved, p = 6.66e-98
- held-out: 104.6 bits saved, z = 6.77, p = 1.29e-11 (threshold 9.09e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 compresses better than when g1 is shuffled, so g1 is tied to the other columns, mainly g2 and g3.

- origin: survey
- exploration: 680.7 bits saved, p < 1e-300
- held-out: 218.1 bits saved, z = 15.26, p = 1.48e-52 (threshold 9.09e-04)

### S17: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 helps predict g2: the two move together beyond chance.

- origin: survey
- exploration: 154.0 bits saved, p = 1.71e-96
- held-out: 44.0 bits saved, z = 7.86, p = 3.74e-15 (threshold 9.09e-04)

### S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 helps predict g1: the two move together beyond chance. This is the strongest pairwise link.

- origin: survey
- exploration: 375.8 bits saved, p < 1e-300
- held-out: 160.7 bits saved, z = 32.69, p = 2.31e-234 (threshold 9.09e-04)

### S20: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Sorting by g2 helps predict g1: the two move together beyond chance.

- origin: survey
- exploration: 296.1 bits saved, p < 1e-300
- held-out: 103.6 bits saved, z = 19.30, p = 5.84e-83 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

Grouping rows by cat, g3 and g1 gives groups that also compress logn, g2 and int better than chance. The likely cause is the g1, g3 and g2 relationship, since the earlier test found no link from the g block to cat, int or logn.

- origin: survey
- exploration: 315.9 bits saved, p = 4.82e-130
- held-out: 120.6 bits saved, z = 11.56, p = 6.84e-31 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int'])

Grouping rows by logn, g2 and int gives groups that also compress cat, g3 and g1 better than chance. This most likely reflects the g2 link to g1 and g3, not a role for logn, int or cat.

- origin: survey
- exploration: 353.0 bits saved, p = 1.77e-97
- held-out: 133.9 bits saved, z = 12.90, p = 4.73e-38 (threshold 9.09e-04)

### S25: cluster(k=4,keep=['logn', 'g2', 'int'],on=['cat', 'g3', 'g1']) | permute_columns(cols=['cat', 'g3', 'g1'])

A finer grouping by cat, g3 and g1 again gives groups that help compress logn, g2 and int. This is consistent with the g block link and adds little beyond it.

- origin: survey
- exploration: 276.7 bits saved, p = 6.16e-63
- held-out: 82.8 bits saved, z = 7.39, p = 1.47e-13 (threshold 9.09e-04)

### F27: sort_by(bins=6,by=['g1', 'g3'],keep=['g2']) | permute_column(col=g2)

Sorting rows jointly by g1 and g3 makes g2 compress better than a shuffled g2, so g2 depends on g1 and g3 together.

- origin: focused
- exploration: 216.8 bits saved, p < 1e-300
- held-out: 91.2 bits saved, z = 16.01, p = 1.14e-57 (threshold 9.09e-04)

## Failed confirmation (1)

- S26: cluster(k=4,keep=['cat', 'g3', 'g1'],on=['logn', 'g2', 'int']) | permute_columns(cols=['logn', 'g2', 'int']) (held-out p = 4.10e-03)
