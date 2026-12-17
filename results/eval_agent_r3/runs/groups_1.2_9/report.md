# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a strong link between g3 and g2, plus a weaker link between g3 and g1. These held up on the held-out part. Most of the other confirmed results seem to be the same g3-g2 link seen through different transforms. Several other candidates did not hold up on the held-out part: the g1-g2 link, and the two-cluster and some four-cluster results. Row order, cat, int and logn showed no reliable structure in the survey. The exact form of the g3-g2 link was not characterized.

## Confirmed (7)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the table as a whole more compressible than when g3 is shuffled. So g3 is linked to the other columns.

- origin: survey
- exploration: 412.0 bits saved, p = 1.50e-96
- held-out: 117.7 bits saved, z = 8.44, p = 3.27e-17 (threshold 8.33e-04)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the table more compressible than when g2 is shuffled. So g2 is linked to the other columns, mainly g3.

- origin: survey
- exploration: 366.5 bits saved, p = 7.66e-137
- held-out: 99.1 bits saved, z = 6.16, p = 7.22e-10 (threshold 8.33e-04)

### S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are sorted by g3, g1 becomes more predictable. g1 is weakly tied to g3.

- origin: survey
- exploration: 56.1 bits saved, p = 3.91e-18
- held-out: 34.3 bits saved, z = 6.68, p = 2.36e-11 (threshold 8.33e-04)

### S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

When rows are sorted by g3, g2 becomes much more predictable. This is the strongest relationship found: g2 depends on g3.

- origin: survey
- exploration: 321.4 bits saved, p < 1e-300
- held-out: 121.9 bits saved, z = 20.97, p = 1.26e-97 (threshold 8.33e-04)

### S25: cluster(k=4,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

Grouping rows by similarity in logn, g1 and g2 gives groups that line up with g3, cat and int. This is probably the g2-g3 link showing up again, not a separate structure.

- origin: survey
- exploration: 224.4 bits saved, p = 4.97e-47
- held-out: 79.6 bits saved, z = 6.13, p = 9.00e-10 (threshold 8.33e-04)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_column(col=g3)

Sorting by g3 makes g1 and g2 together more compressible than when g3 is shuffled. This confirms that g3 carries information about both columns, mostly g2.

- origin: focused
- exploration: 360.0 bits saved, p < 1e-300
- held-out: 132.3 bits saved, z = 27.11, p = 7.27e-162 (threshold 8.33e-04)

### F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 makes g3 more predictable than when g1 is shuffled. g1 and g3 have a modest direct link.

- origin: focused
- exploration: 67.1 bits saved, p = 9.83e-24
- held-out: 23.0 bits saved, z = 4.62, p = 3.80e-06 (threshold 8.33e-04)

## Failed confirmation (5)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.02e-03)
- S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 1.23e-01)
- S23: cluster(k=2,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2']) (held-out p = 7.81e-03)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 2.46e-01)
- S26: cluster(k=4,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 1.84e-02)
