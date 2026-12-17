# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a clear dependence of g2 on g3, with a weaker link between g1 and g3. Both replicated on held-out data. A direct g1–g2 link and the other g1 results did not replicate. The cluster findings are probably this same g3 structure. No link was found for cat, int or logn, and no row-order structure was found. These null results mean only that nothing was detected, not that no link exists.

## Confirmed (6)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Ordering rows by g3 makes the whole table compress better than shuffling g3 does, so g3 is linked to the other columns. The link runs mainly through g2 and, more weakly, g1.

- origin: survey
- exploration: 412.0 bits saved, p = 1.50e-96
- held-out: 117.7 bits saved, z = 8.44, p = 3.27e-17 (threshold 8.33e-04)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Ordering rows by g2 makes the table compress better than shuffling g2 does, so g2 is linked to the other columns. This is mostly its relationship with g3.

- origin: survey
- exploration: 366.5 bits saved, p = 7.66e-137
- held-out: 99.1 bits saved, z = 6.16, p = 7.22e-10 (threshold 8.33e-04)

### S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

With rows sorted by g3, g1 compresses better than when g3 is shuffled. There is a modest dependence between g1 and g3.

- origin: survey
- exploration: 56.1 bits saved, p = 3.91e-18
- held-out: 34.3 bits saved, z = 6.68, p = 2.36e-11 (threshold 8.33e-04)

### S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows sorted by g3, g2 becomes much more compressible than when g3 is shuffled. This is the strongest finding: g2 depends closely on g3, in a smooth way.

- origin: survey
- exploration: 321.4 bits saved, p < 1e-300
- held-out: 121.9 bits saved, z = 20.97, p = 1.26e-97 (threshold 8.33e-04)

### S25: cluster(k=4,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

Rows grouped into clusters by logn, g1 and g2 have more similar g3, cat and int values than shuffled rows do. This most likely reflects the g2–g3 relationship (and perhaps g1), not any role for cat or int.

- origin: survey
- exploration: 224.4 bits saved, p = 4.97e-47
- held-out: 79.6 bits saved, z = 6.13, p = 9.00e-10 (threshold 8.33e-04)

### F27: sort_by(bins=8,by=['g3', 'g1'],keep=['g2']) | permute_columns(cols=['g1', 'g2'])

Sorting by g3 and then g1 makes g2 compress far better than when g1 and g2 are shuffled together relative to g3. This confirms that g2 is tied to g3. It does not show a separate role for g1.

- origin: focused
- exploration: 335.1 bits saved, p < 1e-300
- held-out: 125.0 bits saved, z = 24.03, p = 1.45e-127 (threshold 8.33e-04)

## Failed confirmation (6)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.02e-03)
- S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 1.23e-01)
- S23: cluster(k=2,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2']) (held-out p = 7.81e-03)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 2.46e-01)
- S26: cluster(k=4,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 1.84e-02)
- F28: sort_by(bins=8,by=['g3', 'g2'],keep=['g1']) | permute_column(col=g1) (held-out p = 1.81e-01)
