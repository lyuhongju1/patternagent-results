# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data has one clear structure: g1, g2 and g3 depend on each other, both pairwise and jointly, and this held on the held-out part. The cluster findings are probably this same dependence showing up again. The four-cluster variants did not confirm. logn, cat and int showed no links to the other columns. Row order showed no structure. The tests do not show what form the g dependence takes, such as linear or nonlinear, or whether a shared hidden factor drives it.

## Confirmed (9)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than when g1 is shuffled. g1 is linked to the other columns, mainly g2 and g3.

- origin: survey
- exploration: 872.5 bits saved, p = 1.86e-255
- held-out: 296.3 bits saved, z = 15.79, p = 3.74e-56 (threshold 9.09e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 makes the table compress better than when g2 is shuffled. g2 is linked to the other columns, mainly g1 and g3.

- origin: survey
- exploration: 633.4 bits saved, p = 5.59e-213
- held-out: 237.6 bits saved, z = 13.95, p = 2.95e-44 (threshold 9.09e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 makes the table compress better than when g3 is shuffled. g3 is linked to g1 and g2.

- origin: survey
- exploration: 702.8 bits saved, p < 1e-300
- held-out: 185.0 bits saved, z = 12.22, p = 2.50e-34 (threshold 9.09e-04)

### S8: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

When rows are sorted by g1, g2 becomes more orderly. g1 and g2 are dependent.

- origin: survey
- exploration: 267.6 bits saved, p < 1e-300
- held-out: 82.0 bits saved, z = 13.24, p = 5.25e-40 (threshold 9.09e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

When rows are sorted by g1, g3 becomes more orderly. g1 and g3 are dependent.

- origin: survey
- exploration: 486.3 bits saved, p < 1e-300
- held-out: 152.7 bits saved, z = 30.22, p = 1.11e-200 (threshold 9.09e-04)

### S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

When rows are sorted by g2, g3 becomes more orderly. g2 and g3 are dependent.

- origin: survey
- exploration: 294.7 bits saved, p < 1e-300
- held-out: 97.5 bits saved, z = 18.89, p = 1.28e-79 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into two clusters using g1, logn and int makes the remaining columns compress better than shuffled. The signal most likely comes from g1, because logn and int showed no links of their own.

- origin: survey
- exploration: 508.1 bits saved, p = 4.79e-202
- held-out: 174.1 bits saved, z = 13.58, p = 5.14e-42 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3'])

Grouping rows into two clusters using g2, cat and g3 makes the remaining columns compress better than shuffled. The signal most likely comes from the g2-g3 link and its tie to g1.

- origin: survey
- exploration: 400.0 bits saved, p = 2.30e-137
- held-out: 118.6 bits saved, z = 12.40, p = 2.64e-35 (threshold 9.09e-04)

### F27: sort_by(by=['g1'],keep=['g2', 'g3']) | permute_columns(cols=['g2', 'g3'])

Sorting by g1 makes g2 and g3 together compress better than shuffling them as a pair. g1 is jointly related to g2 and g3.

- origin: focused
- exploration: 634.8 bits saved, p < 1e-300
- held-out: 142.6 bits saved, z = 27.51, p = 1.27e-166 (threshold 9.09e-04)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int']) (held-out p = 6.15e-02)
- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3']) (held-out p = 2.16e-03)
