# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5 (PLACEBO: model saw random scores).

## Summary

The data shows little reliable structure. The confirmed results are weak, and two of them (g3 sorted with g2 kept, and the four-cluster result) did not save bits on held-out data. The rest are small gains tied to single-column value distributions, which are skewed in g2 and logn. I found no convincing link between the categorical or integer columns and the numeric columns. I also found no row-order structure. Most likely the columns are largely independent, apart from possible faint g3–g1 dependence.

## Confirmed (5)

### S3: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 made the table compress somewhat better than when g3 was shuffled. The held-out gain was small and this is weak evidence. It probably reflects g3's own value distribution rather than a link to other columns.

- origin: survey
- exploration: 412.0 bits saved, p = 1.50e-96
- held-out: 117.7 bits saved, z = 8.44, p = 3.27e-17 (threshold 1.00e-03)

### S6: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 gave a modest compression gain over shuffling g2. g2 has a very heavy left tail, so this is most likely its skewed distribution rather than a relationship with other columns. The evidence is weak.

- origin: survey
- exploration: 366.5 bits saved, p = 7.66e-137
- held-out: 99.1 bits saved, z = 6.16, p = 7.22e-10 (threshold 1.00e-03)

### S13: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

Sorting by g3 and keeping g1 gave a small compression gain over shuffling g3. This hints at a faint link between g3 and g1, but the held-out support is marginal.

- origin: survey
- exploration: 56.1 bits saved, p = 3.91e-18
- held-out: 34.3 bits saved, z = 6.68, p = 2.36e-11 (threshold 1.00e-03)

### S15: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

Sorting by g3 and keeping g2 was marked confirmed. However, the held-out data showed no compression gain; the bits saved were slightly negative. The result should be treated as unreliable and not as evidence of a g3–g2 link.

- origin: survey
- exploration: 321.4 bits saved, p < 1e-300
- held-out: 121.9 bits saved, z = 20.97, p = 1.26e-97 (threshold 1.00e-03)

### S25: cluster(k=4,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2'])

Grouping rows into clusters by logn, g1 and g2 and keeping g3, cat and int was marked confirmed. However, on held-out data the clustered table compressed worse than the shuffles. The direction does not replicate, so it should not be read as real cluster structure.

- origin: survey
- exploration: 224.4 bits saved, p = 4.97e-47
- held-out: 79.6 bits saved, z = 6.13, p = 9.00e-10 (threshold 1.00e-03)

## Failed confirmation (5)

- S4: sort_by(by=['g1']) | permute_column(col=g1) (held-out p = 4.02e-03)
- S18: sort_by(by=['g1'],keep=['g2']) | permute_column(col=g1) (held-out p = 1.23e-01)
- S23: cluster(k=2,keep=['g3', 'cat', 'int'],on=['logn', 'g1', 'g2']) | permute_columns(cols=['logn', 'g1', 'g2']) (held-out p = 7.81e-03)
- S24: cluster(k=2,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 2.46e-01)
- S26: cluster(k=4,keep=['logn', 'g1', 'g2'],on=['g3', 'cat', 'int']) | permute_columns(cols=['g3', 'cat', 'int']) (held-out p = 1.84e-02)
