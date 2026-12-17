# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The data shows a robust, direction-independent link between g2 and g3. Grouping rows by logn, g3 and g1 also separates g2, cat and int, probably because of that same link. Several other results were not confirmed: g1's link to g3, the cluster result in the other direction, and the four-cluster version. The data shows no row-order structure. cat, int and logn showed no clear link of their own. The nature of the g2-g3 relationship was not characterised, so it could be a variance link or a nonlinear one.

## Confirmed (5)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than when g2 is shuffled. g2 is tied to the other columns, so ordering by it exposes shared structure.

- origin: survey
- exploration: 167.7 bits saved, p = 1.44e-10
- held-out: 87.0 bits saved, z = 4.59, p = 4.42e-06 (threshold 1.25e-03)

### S4: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than when g3 is shuffled. g3 is tied to the other columns.

- origin: survey
- exploration: 182.2 bits saved, p = 2.71e-12
- held-out: 114.7 bits saved, z = 6.97, p = 3.08e-12 (threshold 1.25e-03)

### S13: sort_by(by=['g2'],keep=['g3']) | permute_column(col=g2)

With rows sorted by g2, the g3 column compresses better than when g2 is shuffled. g2 and g3 are directly related, probably nonlinearly, since g2 has heavy tails.

- origin: survey
- exploration: 86.1 bits saved, p = 1.30e-39
- held-out: 22.4 bits saved, z = 4.31, p = 1.63e-05 (threshold 1.25e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1'])

Rows grouped into two clusters by logn, g3 and g1 differ in g2, cat and int. This is more than shuffling those three columns together would produce. Since g2-g3 is already linked, this may mostly reflect that link.

- origin: survey
- exploration: 104.0 bits saved, p = 2.40e-15
- held-out: 59.6 bits saved, z = 7.46, p = 8.81e-14 (threshold 1.25e-03)

### F27: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

With rows sorted by g3, the g2 column compresses better than when g3 is shuffled. This confirms the g2-g3 link from the other direction.

- origin: focused
- exploration: 78.0 bits saved, p = 2.88e-31
- held-out: 26.8 bits saved, z = 4.45, p = 8.49e-06 (threshold 1.25e-03)

## Failed confirmation (3)

- S18: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3) (held-out p = 2.77e-01)
- S24: cluster(k=2,keep=['logn', 'g3', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 9.23e-02)
- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['logn', 'g3', 'g1']) | permute_columns(cols=['logn', 'g3', 'g1']) (held-out p = 3.70e-03)
