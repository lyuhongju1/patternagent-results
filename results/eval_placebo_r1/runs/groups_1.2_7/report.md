# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no strong, reliable structure. The columns look mostly independent, with no row-order structure. Several results were marked confirmed, but most had held-out gains that were tiny or negative, and the survey shuffles that kept one column's own distribution did not isolate anything clear. The one mildly consistent hint is a weak two-group structure across the columns, and it is modest. I found no solid link between g1, g2, g3, logn, cat and int.

## Confirmed (9)

### S2: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 made the table compress slightly better than the shuffle did. The held-out gain is small and not convincing alone. It most likely reflects the skewed shape of g1, not a link to another column.

- origin: survey
- exploration: 872.5 bits saved, p = 1.86e-255
- held-out: 296.3 bits saved, z = 15.79, p = 3.74e-56 (threshold 9.09e-04)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 was flagged, but the held-out part compressed worse than the shuffle. Treat this as unsupported.

- origin: survey
- exploration: 633.4 bits saved, p = 5.59e-213
- held-out: 237.6 bits saved, z = 13.95, p = 2.95e-44 (threshold 9.09e-04)

### S7: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 gave a small gain over the shuffle. It is probably a marginal effect of g3's own distribution, not a relation to other columns.

- origin: survey
- exploration: 702.8 bits saved, p < 1e-300
- held-out: 185.0 bits saved, z = 12.22, p = 2.50e-34 (threshold 9.09e-04)

### S8: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1)

Sorting by g1 and looking at g2 gave a weak gain that was negative in the exploration part. It is a weak hint of a g1-g2 link at best, and the evidence is inconsistent.

- origin: survey
- exploration: 267.6 bits saved, p < 1e-300
- held-out: 82.0 bits saved, z = 13.24, p = 5.25e-40 (threshold 9.09e-04)

### S12: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g1)

Sorting by g1 and looking at g3 passed the threshold, but the held-out gain was essentially nil. It is not a reliable link between g1 and g3.

- origin: survey
- exploration: 486.3 bits saved, p < 1e-300
- held-out: 152.7 bits saved, z = 30.22, p = 1.11e-200 (threshold 9.09e-04)

### S16: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Sorting by g2 and looking at g3 gave a small held-out gain, but the exploration result went the other way. No consistent g2-g3 link is shown.

- origin: survey
- exploration: 294.7 bits saved, p < 1e-300
- held-out: 97.5 bits saved, z = 18.89, p = 1.28e-79 (threshold 9.09e-04)

### S23: cluster(k=2,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int'])

Grouping rows into two clusters by g1, logn and int, then looking at g2, cat and g3, gave a small gain over the shuffle in both parts. This is the most consistent hint of a weak two-group structure, but it is modest.

- origin: survey
- exploration: 508.1 bits saved, p = 4.79e-202
- held-out: 174.1 bits saved, z = 13.58, p = 5.14e-42 (threshold 9.09e-04)

### S24: cluster(k=2,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3'])

Grouping rows into two clusters by g2, cat and g3, then looking at the other columns, gained in exploration but lost in the held-out part. It is not reliable.

- origin: survey
- exploration: 400.0 bits saved, p = 2.30e-137
- held-out: 118.6 bits saved, z = 12.40, p = 2.64e-35 (threshold 9.09e-04)

### F28: sort_by(by=['g1'],keep=['g3']) | permute_column(col=g3)

Sorting by g1 and shuffling g3 gave a negative gain in both parts. Nothing supports a g1-g3 link.

- origin: focused
- exploration: 485.8 bits saved, p < 1e-300
- held-out: 152.5 bits saved, z = 30.71, p = 4.09e-207 (threshold 9.09e-04)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'g3'],on=['g1', 'logn', 'int']) | permute_columns(cols=['g1', 'logn', 'int']) (held-out p = 6.15e-02)
- S26: cluster(k=4,keep=['g1', 'logn', 'int'],on=['g2', 'cat', 'g3']) | permute_columns(cols=['g2', 'cat', 'g3']) (held-out p = 2.16e-03)
