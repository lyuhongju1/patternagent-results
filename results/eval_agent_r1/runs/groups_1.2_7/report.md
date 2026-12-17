# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three numeric columns g1, g2 and g3 depend on each other, and the dependence held on the held-out data. Each pair is linked, and the links survive when the third column is taken into account. The two-cluster splits confirmed here most likely reflect the same dependence. The data shows no link for logn, int or cat, and no structure in row order. The four-cluster splits did not hold up on held-out data. I did not characterise the shape of the g1, g2, g3 dependence beyond showing that it exists.

## Confirmed (10)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. The other columns are therefore tied to g1, mainly g2 and g3.

- origin: survey
- exploration: 872.5 bits saved, p = 1.86e-255
- held-out: 296.3 bits saved, z = 15.79, p = 3.74e-56 (threshold 8.33e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 helps compression compared with shuffling g2. g2 is linked to the other columns, mainly g1 and g3.

- origin: survey
- exploration: 633.4 bits saved, p = 5.59e-213
- held-out: 237.6 bits saved, z = 13.95, p = 2.95e-44 (threshold 8.33e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 helps compression compared with shuffling g3. g3 is linked to the other columns, mainly g1 and g2.

- origin: survey
- exploration: 702.8 bits saved, p < 1e-300
- held-out: 185.0 bits saved, z = 12.22, p = 2.50e-34 (threshold 8.33e-04)

### S8: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

Ordering by g1 makes g2 more predictable. g1 and g2 are directly related.

- origin: survey
- exploration: 267.6 bits saved, p < 1e-300
- held-out: 82.0 bits saved, z = 13.24, p = 5.25e-40 (threshold 8.33e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Ordering by g1 makes g3 more predictable. This is the strongest pairwise link among the numeric columns.

- origin: survey
- exploration: 486.3 bits saved, p < 1e-300
- held-out: 152.7 bits saved, z = 30.22, p = 1.11e-200 (threshold 8.33e-04)

### S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Ordering by g2 makes g3 more predictable. g2 and g3 are directly related.

- origin: survey
- exploration: 294.7 bits saved, p < 1e-300
- held-out: 97.5 bits saved, z = 18.89, p = 1.28e-79 (threshold 8.33e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into two clusters based on g1, logn and int gives groups that differ in g2, cat and g3. Breaking this link by shuffling loses compression. This is most likely driven by g1, which is related to g2 and g3. The data does not show that logn or int contribute.

- origin: survey
- exploration: 508.1 bits saved, p = 4.79e-202
- held-out: 174.1 bits saved, z = 13.58, p = 5.14e-42 (threshold 8.33e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3'])

Grouping rows into two clusters based on g2, cat and g3 gives groups that differ in g1, logn and int. This is most likely carried by the g1 link to g2 and g3, not by cat, logn or int.

- origin: survey
- exploration: 400.0 bits saved, p = 2.30e-137
- held-out: 118.6 bits saved, z = 12.40, p = 2.64e-35 (threshold 8.33e-04)

### F27: sort_by(bins=6,by=['g1', 'g3'],keep=['g2']) | permute_column(col=g2)

g2 stays predictable from g1 and g3 together. The g2 link is not explained by one partner alone.

- origin: focused
- exploration: 276.4 bits saved, p < 1e-300
- held-out: 85.2 bits saved, z = 14.19, p = 1.06e-45 (threshold 8.33e-04)

### F28: sort_by(bins=6,by=['g2', 'g1'],keep=['g3']) | permute_column(col=g3)

g3 stays predictable from g2 and g1 together. The g3 link is not explained by one partner alone.

- origin: focused
- exploration: 349.0 bits saved, p < 1e-300
- held-out: 95.7 bits saved, z = 18.62, p = 2.24e-77 (threshold 8.33e-04)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int']) (held-out p = 6.15e-02)
- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3']) (held-out p = 2.16e-03)
