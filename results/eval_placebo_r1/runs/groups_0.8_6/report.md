# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

Overall the data looks mostly like independent noise with random row order. The confirmed results are weak. Most held-out gains were tiny, absent or negative. The most notable lead is a faint two-group structure found by clustering on g3, logn and g1. Small links among g1, g2 and g3 are possible but not established. No clear dependence of the numeric columns on cat or int, and no row-order structure, was found.

## Confirmed (7)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 gave a small compression gain over shuffles of g3. On the held-out part the gain was weak and not clearly different from chance, so I treat this as marginal and probably not real.

- origin: survey
- exploration: 247.9 bits saved, p = 2.08e-20
- held-out: 63.4 bits saved, z = 3.71, p = 2.11e-04 (threshold 1.11e-03)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting by g2 gave a small gain on the exploration part. On the held-out part it saved nothing, and it did worse than the shuffles. This is probably not a real pattern, even though it was labeled confirmed.

- origin: survey
- exploration: 254.1 bits saved, p = 2.28e-26
- held-out: 92.0 bits saved, z = 4.96, p = 7.15e-07 (threshold 1.11e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting by g1 gave a weak gain on the held-out part. It is suggestive at best and not clearly different from chance.

- origin: survey
- exploration: 201.0 bits saved, p = 3.67e-39
- held-out: 127.6 bits saved, z = 3.73, p = 1.88e-04 (threshold 1.11e-03)

### S8: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 and looking at g2 gave a small gain on the held-out part. This hints at a weak link between g3 and g2, and the effect is small.

- origin: survey
- exploration: 98.8 bits saved, p = 1.07e-57
- held-out: 25.8 bits saved, z = 4.34, p = 1.40e-05 (threshold 1.11e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and looking at g1 saved nothing on the held-out part, although the result was labeled confirmed. I read this as no useful link between g3 and g1 and treat it with caution.

- origin: survey
- exploration: 115.0 bits saved, p = 1.48e-70
- held-out: 25.4 bits saved, z = 5.64, p = 1.70e-08 (threshold 1.11e-03)

### S15: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

Sorting by g2 and looking at g1 gave a small gain on the held-out part that was not clearly different from chance. It is a weak and unconvincing hint of a link between g2 and g1.

- origin: survey
- exploration: 90.6 bits saved, p = 1.70e-51
- held-out: 29.3 bits saved, z = 5.59, p = 2.28e-08 (threshold 1.11e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows into two clusters by g3, logn and g1 gave a small compression gain in the other columns (g2, cat and int). This hints at two loose groups of rows, but the effect is small and may be an artifact of the clustering.

- origin: survey
- exploration: 150.2 bits saved, p = 6.55e-30
- held-out: 70.6 bits saved, z = 7.16, p = 7.79e-13 (threshold 1.11e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 1.23e-01)
- S26: cluster(k=4,keep=['g3', 'logn', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 4.50e-03)
