# Pattern report (table)

Tests run on the exploration part: 29 (26 survey, 3 focused). Candidate threshold p < 3.45e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 depend on one another. The link holds pairwise and jointly, and it holds within the categories of cat. The cluster-based findings appear to restate this dependence. The data shows no evidence that cat, logn or int are linked to the other columns or to each other. It also shows no row-order structure. I did not establish the form of the g dependence, such as linear versus nonlinear, or whether it comes from a shared latent factor.

## Confirmed (13)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting the table by g1 makes it compress better than when g1 is shuffled. Rows with similar g1 have similar values in the other columns, so g1 is linked to the rest of the table.

- origin: survey
- exploration: 735.4 bits saved, p = 9.12e-221
- held-out: 327.0 bits saved, z = 17.58, p = 3.67e-69 (threshold 7.69e-04)

### S5: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 helps compression compared with shuffling g2, so g2 is linked to other columns.

- origin: survey
- exploration: 623.2 bits saved, p = 2.46e-160
- held-out: 191.0 bits saved, z = 10.38, p = 2.97e-25 (threshold 7.69e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 helps compression compared with shuffling g3, so g3 is linked to other columns.

- origin: survey
- exploration: 508.0 bits saved, p = 2.59e-107
- held-out: 131.4 bits saved, z = 7.81, p = 5.89e-15 (threshold 7.69e-04)

### S10: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

With rows ordered by g1, g2 becomes more compressible than when g1 is shuffled. g1 and g2 are related.

- origin: survey
- exploration: 310.6 bits saved, p < 1e-300
- held-out: 115.7 bits saved, z = 19.39, p = 8.89e-84 (threshold 7.69e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

With rows ordered by g1, g3 becomes more compressible than when g1 is shuffled. g1 and g3 are related.

- origin: survey
- exploration: 220.4 bits saved, p = 5.58e-238
- held-out: 110.8 bits saved, z = 22.14, p = 1.40e-108 (threshold 7.69e-04)

### S21: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows ordered by g2, g3 becomes more compressible than when g2 is shuffled. g2 and g3 are related.

- origin: survey
- exploration: 200.3 bits saved, p = 2.45e-203
- held-out: 56.4 bits saved, z = 10.23, p = 1.42e-24 (threshold 7.69e-04)

### S23: cluster(k=2,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows by similarity in g1, logn and int gives groups that compress g2, g3 and cat better than shuffled groupings. This is most likely carried by g1's link to g2 and g3, not by logn or int.

- origin: survey
- exploration: 406.0 bits saved, p = 3.53e-191
- held-out: 185.2 bits saved, z = 19.41, p = 6.61e-84 (threshold 7.69e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

Grouping rows by similarity in cat, g2 and g3 gives groups that compress g1, logn and int better than shuffled groupings. This is most likely the g2/g3 link to g1.

- origin: survey
- exploration: 323.3 bits saved, p = 2.85e-112
- held-out: 129.4 bits saved, z = 11.73, p = 8.52e-32 (threshold 7.69e-04)

### S25: cluster(k=4,keep=['cat', 'g2', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

A finer grouping of rows by g1, logn and int again compresses the remaining columns better than shuffled data, a weaker version of the same g-column dependence.

- origin: survey
- exploration: 239.0 bits saved, p = 1.53e-55
- held-out: 54.4 bits saved, z = 3.87, p = 1.08e-04 (threshold 7.69e-04)

### S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['cat', 'g2', 'g3']) | permute_columns(cols=['cat', 'g2', 'g3'])

A finer grouping of rows by cat, g2 and g3 compresses g1, logn and int better than shuffled data, consistent with the g-column dependence.

- origin: survey
- exploration: 402.1 bits saved, p = 8.56e-128
- held-out: 116.8 bits saved, z = 10.13, p = 4.05e-24 (threshold 7.69e-04)

### F27: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_columns(cols=['g2', 'g3'])

Ordering by g1 makes g2 and g3 together more compressible than when they are shuffled as a pair against g1. The g2/g3 pair depends on g1.

- origin: focused
- exploration: 518.6 bits saved, p < 1e-300
- held-out: 193.7 bits saved, z = 31.38, p = 4.35e-216 (threshold 7.69e-04)

### F28: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g3)

Ordering by g2 makes g3 more compressible than when g3 is shuffled, confirming a direct g2–g3 link.

- origin: focused
- exploration: 200.5 bits saved, p < 1e-300
- held-out: 55.9 bits saved, z = 11.38, p = 5.15e-30 (threshold 7.69e-04)

### F29: sort_by(bins=4,by=['cat', 'g1'],keep=['g2']) | permute_column(col=g2)

Within groups defined by cat, ordering by g1 still makes g2 more compressible than shuffling g2. The g1–g2 link holds inside the categories and is not just a category effect.

- origin: focused
- exploration: 80.4 bits saved, p = 2.69e-38
- held-out: 71.7 bits saved, z = 4.36, p = 1.32e-05 (threshold 7.69e-04)

## Failed confirmation (0)

(none)
