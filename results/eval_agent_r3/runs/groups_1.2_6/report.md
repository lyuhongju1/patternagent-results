# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three g columns (g1, g2, g3) are dependent on one another, and this held on the held-out data. g3 depends on g1 and g2 jointly. The cluster findings most likely restate this dependence. Not found: any link between cat, int or logn and the g block or each other. Also not found: any structure in row order. The tests do not say whether the g dependence is linear or nonlinear.

## Confirmed (11)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Ordering rows by g1 makes the whole table more compressible than ordering shuffled copies. g1 is tied to other columns, and the g-columns carry most of that tie.

- origin: survey
- exploration: 735.4 bits saved, p = 9.12e-221
- held-out: 327.0 bits saved, z = 17.58, p = 3.67e-69 (threshold 9.09e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the table more compressible, so g2 is linked to other columns.

- origin: survey
- exploration: 623.2 bits saved, p = 2.46e-160
- held-out: 191.0 bits saved, z = 10.38, p = 2.97e-25 (threshold 9.09e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table more compressible, so g3 is linked to other columns.

- origin: survey
- exploration: 508.0 bits saved, p = 2.59e-107
- held-out: 131.4 bits saved, z = 7.81, p = 5.89e-15 (threshold 9.09e-04)

### S10: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

With rows sorted by g1, g2 becomes easier to compress. g1 and g2 are directly dependent.

- origin: survey
- exploration: 310.6 bits saved, p < 1e-300
- held-out: 115.7 bits saved, z = 19.39, p = 8.89e-84 (threshold 9.09e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

With rows sorted by g1, g3 becomes easier to compress. g1 and g3 are directly dependent.

- origin: survey
- exploration: 220.4 bits saved, p = 5.58e-238
- held-out: 110.8 bits saved, z = 22.14, p = 1.40e-108 (threshold 9.09e-04)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows sorted by g2, g3 becomes easier to compress. g2 and g3 are directly dependent.

- origin: survey
- exploration: 200.3 bits saved, p = 2.45e-203
- held-out: 56.4 bits saved, z = 10.23, p = 1.42e-24 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into clusters using g1, logn and int gives groups that differ in g2 and g3. This most likely reflects the g1 link to g2 and g3 rather than anything about logn or int.

- origin: survey
- exploration: 406.0 bits saved, p = 3.53e-191
- held-out: 185.2 bits saved, z = 19.41, p = 6.61e-84 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows into clusters using cat, g2 and g3 gives groups that differ in g1. This most likely reflects the g2 and g3 link to g1.

- origin: survey
- exploration: 323.3 bits saved, p = 2.85e-112
- held-out: 129.4 bits saved, z = 11.73, p = 8.52e-32 (threshold 9.09e-04)

### S25: cluster(k=4,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

A finer clustering on g1, logn and int again gives groups that differ in g2 and g3. This is a weaker version of the same g-column dependence.

- origin: survey
- exploration: 239.0 bits saved, p = 1.53e-55
- held-out: 54.4 bits saved, z = 3.87, p = 1.08e-04 (threshold 9.09e-04)

### S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

A finer clustering on cat, g2 and g3 again gives groups that differ in g1. This is the same g-column dependence seen through clusters.

- origin: survey
- exploration: 402.1 bits saved, p = 8.56e-128
- held-out: 116.8 bits saved, z = 10.13, p = 4.05e-24 (threshold 9.09e-04)

### F27: sort_by(bins=8,by=['g1', 'g2'],keep=['g3']) | permute_column(col=g3)

Sorting by g1 and g2 together makes g3 easier to compress. g3 depends on the two of them jointly, beyond what the pairwise links explain.

- origin: focused
- exploration: 172.2 bits saved, p = 7.99e-197
- held-out: 72.1 bits saved, z = 12.70, p = 6.04e-37 (threshold 9.09e-04)

## Failed confirmation (0)

(none)
