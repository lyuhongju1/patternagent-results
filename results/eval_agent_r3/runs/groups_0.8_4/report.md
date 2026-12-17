# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a real link between g2 and g3, seen from both sides and holding on held-out data. A grouping result involving g2, cat and int also held, but it probably reflects the same g2-g3 link. It does not show a link of g1 to g3, row-order structure, or a mixture within g2 and g3. The other cluster variants did not hold up on held-out data.

## Confirmed (5)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than when g2 is shuffled. g2 is tied to the other columns, so ordering by it exposes shared structure.

- origin: survey
- exploration: 167.7 bits saved, p = 1.44e-10
- held-out: 87.0 bits saved, z = 4.59, p = 4.42e-06 (threshold 1.25e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to the other columns, most plausibly to g2.

- origin: survey
- exploration: 182.2 bits saved, p = 2.71e-12
- held-out: 114.7 bits saved, z = 6.97, p = 3.08e-12 (threshold 1.25e-03)

### S13: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows sorted by g2, the g3 column compresses better than it does when g2 is shuffled. g2 and g3 are linked.

- origin: survey
- exploration: 86.1 bits saved, p = 1.30e-39
- held-out: 22.4 bits saved, z = 4.31, p = 1.63e-05 (threshold 1.25e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1'])

Grouping rows by similarity in logn, g3 and g1 gives groups that line up with g2, cat and int better than shuffled data does. This is probably driven mainly by the g3-g2 link. The data does not show which column carries it.

- origin: survey
- exploration: 104.0 bits saved, p = 2.40e-15
- held-out: 59.6 bits saved, z = 7.46, p = 8.81e-14 (threshold 1.25e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g2)

With rows sorted by g3, the g2 column compresses better than it does when g2 is shuffled. The g2-g3 link therefore shows up in both directions.

- origin: focused
- exploration: 76.8 bits saved, p = 3.70e-35
- held-out: 27.0 bits saved, z = 4.94, p = 7.87e-07 (threshold 1.25e-03)

## Failed confirmation (3)

- S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S24: cluster(k=2,keep=['logn', 'g3', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 9.23e-02)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 3.70e-03)
