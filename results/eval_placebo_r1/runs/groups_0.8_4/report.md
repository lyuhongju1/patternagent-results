# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows no reliable structure. Columns look independent and row order carries no pattern. The four results marked confirmed show little or no real compression gain on held-out data, and some have the wrong sign. They look like quirks of the testing and not real patterns. I did not find any link between cat or int and the numeric columns.

## Confirmed (4)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 made the table compress slightly better than after shuffling g2. This is weak. The held-out saving is small and the effect looks like a marginal-distribution artifact, not a clear link between g2 and the other columns.

- origin: survey
- exploration: 167.7 bits saved, p = 1.44e-10
- held-out: 87.0 bits saved, z = 4.59, p = 4.42e-06 (threshold 1.43e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting by g3 was flagged as confirmed. On held-out data the compression went the wrong way, so this is probably not a real pattern.

- origin: survey
- exploration: 182.2 bits saved, p = 2.71e-12
- held-out: 114.7 bits saved, z = 6.97, p = 3.08e-12 (threshold 1.43e-03)

### S13: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

Sorting by g2 and looking at g3 gave a small saving over shuffles of g2. The held-out effect is marginal, so a real link between g2 and g3 is doubtful.

- origin: survey
- exploration: 86.1 bits saved, p = 1.30e-39
- held-out: 22.4 bits saved, z = 4.31, p = 1.63e-05 (threshold 1.43e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1'])

Grouping rows into two clusters based on logn, g3 and g1 did not compress g2, cat and int better than shuffles did. The held-out result saved no bits. Its flagged significance does not match a real compression gain, so I would not rely on it.

- origin: survey
- exploration: 104.0 bits saved, p = 2.40e-15
- held-out: 59.6 bits saved, z = 7.46, p = 8.81e-14 (threshold 1.43e-03)

## Failed confirmation (3)

- S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S24: cluster(k=2,keep=['logn', 'g3', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 9.23e-02)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 3.70e-03)
