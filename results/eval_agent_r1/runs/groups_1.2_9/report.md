# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a confirmed dependence of g2 on g3, with a weaker link between g3 and g1. Cluster structure across the columns is also confirmed, and it probably comes mostly from the g2-g3 link. It does not show any link involving row order, cat, int or logn on their own. Several weaker g1 and cluster results did not hold on held-out data. I did not test whether the g1 link is separate from the g2 link, or what form the g2-g3 relationship takes.

## Confirmed (7)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table more compressible than ordering shuffled copies of g3. g3 is linked to the other columns rather than being independent noise.

- origin: survey
- exploration: 412.0 bits saved, p = 1.50e-96
- held-out: 117.7 bits saved, z = 8.44, p = 3.27e-17 (threshold 8.33e-04)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 also compresses better than the shuffled baseline. g2 is tied to the other columns, consistent with its link to g3.

- origin: survey
- exploration: 366.5 bits saved, p = 7.66e-137
- held-out: 99.1 bits saved, z = 6.16, p = 7.22e-10 (threshold 8.33e-04)

### S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, g1 becomes more predictable. Shuffling g3 removes this, so g1 carries a modest link to g3.

- origin: survey
- exploration: 56.1 bits saved, p = 3.91e-18
- held-out: 34.3 bits saved, z = 6.68, p = 2.36e-11 (threshold 8.33e-04)

### S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

When rows are sorted by g3, g2 becomes much more predictable. Shuffling g3 removes this, so g2 is strongly tied to g3. This is the clearest relationship in the data.

- origin: survey
- exploration: 321.4 bits saved, p < 1e-300
- held-out: 121.9 bits saved, z = 20.97, p = 1.26e-97 (threshold 8.33e-04)

### S25: cluster(k=4,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

Grouping rows into clusters by logn, g1 and g2 gives groups that also line up with g3, cat and int. This points to shared group structure, probably driven mainly by the g2-g3 link.

- origin: survey
- exploration: 224.4 bits saved, p = 4.97e-47
- held-out: 79.6 bits saved, z = 6.13, p = 9.00e-10 (threshold 8.33e-04)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Sorting by g3 makes g1 and g2 together more compressible than when they are shuffled as a pair. Their joint dependence on g3 holds on held-out data.

- origin: focused
- exploration: 358.7 bits saved, p < 1e-300
- held-out: 132.0 bits saved, z = 25.22, p = 2.40e-140 (threshold 8.33e-04)

### F28: sort_by(bins=2,by=['g3'],keep=['g2']) | permute_column(col=g2)

Even a coarse split of rows by g3 into two levels makes g2 more compressible. The g2 dependence on g3 is broad and is not a fine-grained effect.

- origin: focused
- exploration: 319.9 bits saved, p < 1e-300
- held-out: 121.5 bits saved, z = 22.03, p = 1.46e-107 (threshold 8.33e-04)

## Failed confirmation (5)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.02e-03)
- S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 1.23e-01)
- S23: cluster(k=2,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2']) (held-out p = 7.81e-03)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 2.46e-01)
- S26: cluster(k=4,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 1.84e-02)
