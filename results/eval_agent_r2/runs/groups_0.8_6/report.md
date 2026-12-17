# Pattern report (table)

Tests run on the exploration part: 28 (26 survey, 2 focused). Candidate threshold p < 3.57e-04 (alpha 0.01 / tests). Model: claude-sonnet-5-5.

## Summary

The three continuous columns g1, g2 and g3 are linked to one another. The link is strongest between g3 and each of the other two, and g3 also explains g1 and g2 jointly. A coarse two-group split on g3, logn and g1 also tells us something about g2. The data showed no reliable link between cat, int or logn and the other columns. It also showed no structure along the row order. A finer four-group split did not hold on held-out data. The tests show that the links exist. They do not show their exact shape or cause.

## Confirmed (8)

### S2: sort_by(by=['g3']) | permute_column(col=g3)

Sorting rows by g3 makes the table compress better than for shuffles. The other columns carry structure tied to g3, so this is a cross-column link and not row-order drift.

- origin: survey
- exploration: 247.9 bits saved, p = 2.08e-20
- held-out: 63.4 bits saved, z = 3.71, p = 2.11e-04 (threshold 1.00e-03)

### S3: sort_by(by=['g2']) | permute_column(col=g2)

Sorting rows by g2 makes the table compress better than for shuffles. The other columns carry structure tied to g2.

- origin: survey
- exploration: 254.1 bits saved, p = 2.28e-26
- held-out: 92.0 bits saved, z = 4.96, p = 7.15e-07 (threshold 1.00e-03)

### S6: sort_by(by=['g1']) | permute_column(col=g1)

Sorting rows by g1 makes the table compress better than for shuffles. The other columns carry structure tied to g1.

- origin: survey
- exploration: 201.0 bits saved, p = 3.67e-39
- held-out: 127.6 bits saved, z = 3.73, p = 1.88e-04 (threshold 1.00e-03)

### S8: sort_by(by=['g3'],keep=['g2']) | permute_column(col=g3)

When rows are ordered by g3, g2 becomes more predictable. The two columns are linked.

- origin: survey
- exploration: 98.8 bits saved, p = 1.07e-57
- held-out: 25.8 bits saved, z = 4.34, p = 1.40e-05 (threshold 1.00e-03)

### S11: sort_by(by=['g3'],keep=['g1']) | permute_column(col=g3)

When rows are ordered by g3, g1 becomes more predictable. The two columns are linked.

- origin: survey
- exploration: 115.0 bits saved, p = 1.48e-70
- held-out: 25.4 bits saved, z = 5.64, p = 1.70e-08 (threshold 1.00e-03)

### S15: sort_by(by=['g2'],keep=['g1']) | permute_column(col=g2)

When rows are ordered by g2, g1 becomes more predictable. The two columns are linked.

- origin: survey
- exploration: 90.6 bits saved, p = 1.70e-51
- held-out: 29.3 bits saved, z = 5.59, p = 2.28e-08 (threshold 1.00e-03)

### S23: cluster(k=2,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1'])

Grouping rows into two clusters based on g3, logn and g1 makes the table compress better than for shuffles. The clusters carry information about g2. This points to two regimes in the data, though the held-out part did not support a finer split into four groups.

- origin: survey
- exploration: 150.2 bits saved, p = 6.55e-30
- held-out: 70.6 bits saved, z = 7.16, p = 7.79e-13 (threshold 1.00e-03)

### F27: sort_by(by=['g3'],keep=['g1', 'g2']) | permute_columns(cols=['g1', 'g2'])

Ordering rows by g3 makes g1 and g2 together more predictable. This holds even when the two are shuffled as a pair, so the link to g3 goes beyond any link between g1 and g2 themselves.

- origin: focused
- exploration: 130.7 bits saved, p = 2.47e-78
- held-out: 51.1 bits saved, z = 4.27, p = 1.97e-05 (threshold 1.00e-03)

## Failed confirmation (2)

- S25: cluster(k=4,keep=['g2', 'cat', 'int'],on=['g3', 'logn', 'g1']) | permute_columns(cols=['g3', 'logn', 'g1']) (held-out p = 1.23e-01)
- S26: cluster(k=4,keep=['g3', 'logn', 'g1'],on=['g2', 'cat', 'int']) | permute_columns(cols=['g2', 'cat', 'int']) (held-out p = 4.50e-03)
