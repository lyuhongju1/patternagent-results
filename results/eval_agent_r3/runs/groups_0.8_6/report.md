# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three Gaussian-like columns g1, g2 and g3 depend on each other. This held in every pairwise sort and in two-cluster groupings, and it replicated on held-out data. Not supported: any link from logn, cat or int to the rest, any row-order structure, and the finer four-cluster groupings. The joint g1-and-g2 sort test did not replicate. The form of the dependence (linear or not) was not tested.

## Confirmed (8)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is linked to the other columns, so its values line up with them.

- origin: survey
- exploration: 247.9 bits saved, p = 2.08e-20
- held-out: 63.4 bits saved, z = 3.71, p = 2.11e-04 (threshold 9.09e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 makes the table compress better than when g2 is shuffled. g2 is linked to the other columns.

- origin: survey
- exploration: 254.1 bits saved, p = 2.28e-26
- held-out: 92.0 bits saved, z = 4.96, p = 7.15e-07 (threshold 9.09e-04)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting by g1 makes the table compress better than when g1 is shuffled. g1 is linked to the other columns.

- origin: survey
- exploration: 201.0 bits saved, p = 3.67e-39
- held-out: 127.6 bits saved, z = 3.73, p = 1.88e-04 (threshold 9.09e-04)

### S8: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows ordered by g3, g2 compresses better than when g3 is shuffled. g2 and g3 depend on each other.

- origin: survey
- exploration: 98.8 bits saved, p = 1.07e-57
- held-out: 25.8 bits saved, z = 4.34, p = 1.40e-05 (threshold 9.09e-04)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows ordered by g3, g1 compresses better than when g3 is shuffled. g1 and g3 depend on each other.

- origin: survey
- exploration: 115.0 bits saved, p = 1.48e-70
- held-out: 25.4 bits saved, z = 5.64, p = 1.70e-08 (threshold 9.09e-04)

### S15: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

With rows ordered by g2, g1 compresses better than when g2 is shuffled. g1 and g2 depend on each other.

- origin: survey
- exploration: 90.6 bits saved, p = 1.70e-51
- held-out: 29.3 bits saved, z = 5.59, p = 2.28e-08 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows into two clusters by g3, logn and g1 puts similar g2, cat and int values together better than shuffling those three columns would. This is probably carried mainly by the link between g1, g3 and g2. The data does not show whether cat or int contribute.

- origin: survey
- exploration: 150.2 bits saved, p = 6.55e-30
- held-out: 70.6 bits saved, z = 7.16, p = 7.79e-13 (threshold 9.09e-04)

### F28: cluster(k=2,keep=['g2', 'logn'],on=['g3', 'g1']) | permute_columns(cols=['g3', 'g1'])

Grouping rows into two clusters by g3 and g1 makes g2 and logn compress better than shuffling g3 and g1 would. This is consistent with g2 depending on g1 and g3. It does not show that logn is involved.

- origin: focused
- exploration: 78.3 bits saved, p = 8.01e-34
- held-out: 24.4 bits saved, z = 4.65, p = 3.34e-06 (threshold 9.09e-04)

## Failed confirmation (3)

- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 1.23e-01)
- S26: cluster(k=4,keep=['g3', 'logn', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 4.50e-03)
- F27: sort_by(by=['g1'],keep=['g3', 'g2']) | permute_column(col=g1) (held-out p = 4.10e-02)
